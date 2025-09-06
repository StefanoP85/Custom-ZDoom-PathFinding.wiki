# The ZScript module
This is where the fun part resides, and the navmesh is actually used.
The navmesh files are stored in a specific directory in the mod, with the name **navmeshes**; I chose this name because it mimics other fundamental directories in ZDoom mods, like **maps**. Each navmesh file must be named exactly like the map being used and with the .TXT extension.
The ZScript module parses the appropriate file for the current map being loaded, and also allocates some space, in order to reduce the stress on the garbage collector: this space is used later by the A* algorithm.

## The data classes
The classes that represents data are descendants of the abstract class TCustomNavMesh, that does nothing but providing a common ancestor.
For example, each line is represented by an instance of this class; each line requires 16 bytes; the MapLinedef field references the LINEDEF in the map, and can be used appropriately.

```
class TNavMeshLine : TCustomNavMesh
{
	short X1, Y1, X2, Y2;
	int Portal;
	short MapLinedef;
	short Flags;
}
```

The polygons also contain references to the SECTOR, and may be stacked if 3D sectors are present: so each polygon contains information about the floor and ceiling heights.

```
class TNavMeshPolygon : TCustomNavMesh
{
	short HeightFloor, HeightCeiling;
	int LineFirst, LineCount;
	short MapSector;
	short Flags;
}
```

## The TNavMeshReader class
This class contains a very simple lexer for the navmesh files, that at this points I will examplain in details.
One navmesh file must start with the `# ZDOOMNAVMESH` comment, like the IQE models must have the `# Inter-Quake Export` comment at their start.
The # character introduces a comment until the end of the line.
The L character defines a line: the syntax is `l x1 y1 x2 y2 portal linedef flags`, where the first four numbers are the coordinates of the two limiting vertices, then the **portal** is the index of the connected polygon or -1 if the line is not a portal, the **linedef** is the index of the LINEDEF being referenced or -1, and the flags are used for future behaviors, for example doors have Flags = 1.
The P character defines a polygon: the syntax is `p floor ceiling first_line count_lines sector flags`, where the first two numbers are the heights of floor and ceiling respectively, **first_line** is the index of the first **line**, **count_lines** is the number of **lines**, the **sector** is the index of the SECTOR being referenced and the flags are used for future behaviors; 3D sectors have Flags = 1 and swimmable sectors have Flags = 3.
The O character specifies the cells space partitioning origins and size: the syntax is `o offset_x offset_y num_x num_y`, where **offset_x** and **offset_y** define the origins of coordinates and **num_x** and **num_y** define the number of cells in the two coordinates.
The C character specifies a cell: the syntax is `c cell polygon1 polygon2 polygon3...`, where **cell** is the index of the cell being specified followed by the index of polygons that have points contained in that cell.
For performance reasons, the cells are stored in two arrays: a positional array and the effective array.

## The TNavMeshBuilder class
This class builds a navigation mesh from the geometry of the map. It performs three steps:
1. PreProcessMapData(): builds some caches, improving the performances of the algorithms.
2. ProcessSector(int SectorNumber): builds the mesh from the specified SECTOR; it's called from a TNavMeshBuilderWorker, an instance of a Thinker, that runs every tick for up to 10 milliseconds; this avoids delays in the loading of the map; each time a SECTOR is processed, the mesh data is added to the navigation mesh, using "FAT-like" arrays structures and the "Per-sector polygons chain", in order to be efficient, and allow partial usage of the A* algorithm.
3. ProcessCells(): builds the cells space partitioning system and deleted the "Per-sector polygons chain"; the cells space partitioning system is faster and more space efficient.

## The TNavMesh class
This class contains all the data read from the navmesh file and also some functions, that enable the agents to use the path finding algorythm.
I'll describe some functions here.
The function **int SearchPolygon(Vector3 Point)** searchs the polygon, that contains the specified point. If the cells space partitioning is available, it's used to boost the efficiency, but the function can also work without that information, only slower. I recommend to use the cells space partitioning, however.
The function **bool SearchRoute(int StartPolygon, int StopPolygon, in out Array<TNavRoute> Route)** performs the **[A* search algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm)**, with the specified polygons.
The function **bool UpdateRoute(int LastStopPolygon, int CurrentStopPolygon, in out Array<TNavRoute> Route)** performs a small correction to an existing route, in order to improve the computational cost of the mod. Let's take this example.

[[https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/Map01.png|alt=Map01.png]]

Suppose the navmesh agent is located in sector 1 and the target is in sector 3. If the target moves to the sector 4 during the chase, the route needs to be updated as well. This functions checks first if the target is in the same sector as before, so nothing will be changed; if the target moved, then this function will check all the connected polygons of sector 3, and if it also fails, then a new route is calculated. The reason is that actors typically move between connected sectors, and rarely they move over large distances in a short time; so this function will perform a small correction, if only one sector is to be added to the route, and only if this is not the case, a new route is searched, because this may be a costy operation.
This optimization might fail, if the time is frozen and an actor effectively moves far away before restarting again: in that case, a new route is needed.

## The level handler
This class is as simple as possible: all it does is to load the navmesh from the lump. It must be referenced in MAPINFO, to work properly.

```
// Level handler, that instantiates the NavMesh.
class TNavMeshHandler : EventHandler
{
	TNavMesh NavMesh;
	override void WorldLoaded(WorldEvent E)
	{
		NavMesh = TNavMesh.Create();
		TNavMeshReader NavMeshReader = TNavMeshReader.Create();
		if (!NavMeshReader.Read(Level.MapName, NavMesh))
		{
			TNavMeshBuilder NavMeshBuilder = TNavMeshBuilder.Create();
			NavMeshBuilder.Build(NavMesh, 64, 32);
			TNavMeshBuilderWorker NavMeshBuilderWorker = New('TNavMeshBuilderWorker');
			NavMeshBuilderWorker.Link(NavMeshBuilder);
		}
	}
	override void WorldUnloaded(WorldEvent E)
	{
		NavMesh.Destroy();
		NavMesh = null;
	}
}
```

## The navigation agent
This is the most important class; actually I provide you an example. I'm using Inkoalawetrust's [KAI](https://github.com/inkoalawetrust/KAI) library, to perform the actual movements.
The example class contains some variables and functions, whose names start with "Route": these are the following.
The variable **bool RouteActive** is true, if a route has been calculated.
The variable **Array<TNavRoute> Route** stores the points of the route; the points are the centers of the portals, hence the "portal system".
The variable **int RouteStep** stores the current position of the navigation agent: the index 0 is the destination point, while the last index is the current position's portal point; this index is decresed during the chase, until the agent is able to see and attack the target, instead of resizing the array, reducing the stress on the garbage collector of ZDoom's ZScript.
The variable **int RouteLastSelfPolygon** stores the location of the navigation agent in the navmesh.
The variable **int RouteLastTargetPolygon** stores the location of the target in the navmesh.
The function **void RouteBegin()** initializes the chase against the target, if a **Route** has been calculated.
The function **void RouteEnd()** finalizes the chase and clears the **Route** array.
The function **bool RouteSearch(Vector3 Destination)** calls the A* search algorithm of the navmesh, returning true if succeding.
The function **void RouteChase(Vector3 Destination)** maintains the **Route** as explained above, and actually moves the navigation agent through the call to the function **KAI_MoveTowards** of Inkoalawetrust's [KAI](https://github.com/inkoalawetrust/KAI) library.
The function **void SightChase()** is used to chase the target, if a line of sight exists between the agent and the target, eventually performing an attack. It uses only Inkoalawetrust's [KAI](https://github.com/inkoalawetrust/KAI) library functions.
The function **void A_CustomChase()** is the main chase action function of the example: it uses both RouteChase and SightChase appropriately.