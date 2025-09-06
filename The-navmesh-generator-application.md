# The navmesh generator application
The generator application is written in C# and consists of the following modules.

**Archives.cs** contains the code to parse WAD and PK3 files, and also TEXTMAP data from a simple TXT file.
**Builder.cs** contains the navmesh generation functions, including the **triangulation by ear clipping** and the **Hertel-Mehlhorn algorithm**.
**Parsers.cs** contains a very simple text parsers for the TEXTMAP data.

## The portal system
As explained [here](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/wiki/The-navigation-mesh#the-portal-system), my code uses a "portal system", with portals connecting adjacent polygons; the center of the portal lines are the points, which navigators try to reach.
You can exclude specific sectors and linedefs, by using the custom UDMF field `user_nocast` with type `Boolean` and value set to `true`, so my system should be compatible with [Disasteroftheuniverse's zdoom navmesh generator](https://github.com/disasteroftheuniverse/zdoom-navmesh-generator).

## Map viewer
The application has a built-in map viewer, that shows the NavMesh lines in addition to the map itself.
In the map viewer, press the ARROW KEYS to move slowly and SHIFT + ARROW KEYS to move faster. The HOME key centers the view on the (0,0) point.
The WHITE lines are blocking, the GRAY lines are passable by monsters.
The BLUE lines are portals in the NavMesh, the RED lines are NavMesh boundaries (no portals).

![MapViewer 1](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/MapView0.png)

![MapViewer 2](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/MapView1.png)

## Sector splittings
The first operation done on the game sectors is the "splitting" of closed regions into polygons, that can be passed to the subsequent functions, in this order:

1. GetPolygonGroups --> split the SECTOR into "Polygon groups"
2. RemoveHoles --> remove holes by adding new lines, "circumveinting" them
3. Triangulation_EC --> split the resulting polygons into triangles
4. ConvexPartition_HM --> combining the triangles into convex polygons

The problem is hard: I found some heuristics, to solve it in a reasonable way, but it could potentially fail, in very complex occurrences. I developed a VBA macro in Excel, to test these heuristics, and I share them too.

![Paper idea](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/Idea.jpg)

![Excel example 1](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/IMG0.png)

![Excel example 1](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/IMG1.png)

![Excel example 1](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/IMG2.png)

Example of a SECTOR in Doom's map E1M3, that will cause the algorithm to fail: the selected LINEDEF does not end at an adjacent LINEDEF, so the entire SECTOR can not be split.

![Excel example 1](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/SectorError.png)
