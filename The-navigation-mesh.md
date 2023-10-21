# The navigation mesh
The navigation mesh is a plain text file, that contains basic definitions. A specific application generates the navigation mesh from the map definition, that can come from a WAD or PK3 file.

## A basic example
The following image depicts a level, consisting of 4 sectors and 21 lines: three lines are double sided.

[[https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/Map01.png|alt=Map01.png]]

The internal representation of the navigation mesh is just as simple as two tables, like these in Microsoft Excel: the X1, X2, Y1 and Y2 coordinates are integer values, that I omitted for simplicity representation.

[[https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/Map02.png|alt=Map02.png]]

The sectors are called **polygons** internally, and each one consists of a number of **lines**; each line has the coordinates of the limiting vertices and a "portal", that is a polygon index, if the line is a portal.

## The portal system
The navmesh consists of lines arranged into polygons, with some specific behavior. A map definition in ZDoom uses basic core elements, that are VERTEX, LINEDEF, SIDEDEF, SECTOR, THING and possibly others, and they are scrambled and rearranged into the two basic tables of **lines** and **polygons**, in order to be fast and efficient in ZScript.
First of all, all **polygons** must be simple and convex: that's needed for testing quickly, if a point is inside a polygon; the **lines** must be also sorted in counterclockwise order. The C# application uses compact and efficient code to produce these tables properly.
Now, imagine an actor in polygon 1 and the target in polygon 4: all it need to reach its destination is to walk through the portals between sectors 1 and 2, then 2 and 3 and finally 3 and 4. The most important difference between my portal system and the similar navmesh tool by [Disasteroftheuniverse' path finding](https://github.com/disasteroftheuniverse/zdoom-pathfinding) is that my routes are centered on portals instead of the centroids of the sectors.

## How polygons are built
Now take a look at the following image: ZDoom allows you to create complex geometric sectors, that may be composed of multiple parts, and even inner parts, which can contains further inner parts and so on; the sector with number 6 for example has a multiple depth of elementary "parts".

[[https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/Map03.png|alt=Map03.png]]

My C# application processes each sectors and the first thing it does, is to split these complex geometric structures into a list of elementary ones: each "part" is called a "PolygonGroup", that consists of only one external closed perimeter of lines and zero or more "holes" internally; the external perimeter of lines is sorted in counterclockwise order and the holes are sorted in clockwise order.
The second step is simply the removal of the holes.
The third step consists of a **triangulation by ear clipping** of the polygons, a fundamental step, because the navmesh needs convex polygons to work.
The fourth step is the **Hertel-Mehlhorn algorithm**, that produces the final list of polygons.
Finally, the application builds the portals, using also doors and teleporters that monsters can use, and even 3D sectors.
For example, this is the infamous E1M1 map of shareware Doom, after the third step: the portal lines are renderd in blue, the non-portal ones are rendered in red.

[[https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/E1M1_EC.png|alt=E1M1 with Ear Clipping.png]]

The previous image shows the triangles produced after the **triangulation by ear clipping**, and you can see many little polygons; the following image shows the application of the **Hertel-Mehlhorn algorithm**, the same colors for portal lines (blue), and non-portal (red).

[[https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/E1M1_HM.png|alt=E1M1 with Hertel-Mehlhorn.png]]

## Special lines
In addition to the standard portals, the doors and teleporters are included as portals, provided they can be used by monsters and their triggers are repeatable. You can inspect the C# application to detect, which line specials are used as portals.

## Cells partition space
In addition to the list of **lines** and **polygons**, the navmesh contains also a **cells space partitioning system**, that works like the BLOCKMAP of the ZDoom's BSP: each cell is always a square of 256 x 256 map units, and the cells are always located at coordinates that are multiples of 256, in order to boost the performance in ZScript.