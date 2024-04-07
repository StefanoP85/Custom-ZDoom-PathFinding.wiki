# The navmesh generator application
The generator application is written in C# and consists of the following modules.

**Archives.cs** contains the code to parse WAD and PK3 files, and also TEXTMAP data from a simple TXT file.
**Builder.cs** contains the navmesh generation functions, including the **triangulation by ear clipping** and the **Hertel-Mehlhorn algorithm**.
**Parsers.cs** contains a very simple text parsers for the TEXTMAP data.

## The portal system
As explained [here](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/wiki/The-navigation-mesh#the-portal-system), my code uses a "portal system", with portals connecting adjacent polygons; the center of the portal lines are the points, which navigators try to reach.
You can exclude specific sectors and linedefs, by using the custom UDMF field `user_nocast` with type `Boolean` and value set to `true`, so my system should be compatible with [Disasteroftheuniverse's zdoom navmesh generator](https://github.com/disasteroftheuniverse/zdoom-navmesh-generator).

## Action specials
My generator app will automatically exclude the sectors from the navmesh, that can cause crushing damages; the list of action specials involved is contained in the function `TNavMesh::CheckLinedefCrushing‎`.
The doors are considered portals, if they can be operated by monsters and are repeatable; the list of action specials of doors is contained in the function `TNavMesh::CheckLinedefDoor‎`.
The teleporters are also considered portals, same as before, only if they can be operated by monsters and are repeatable; the actions specials considered valid teleporters are contained in the function `TNavMesh::CheckLinedefTeleporter‎`.

## Map viewer
The application has a built-in map viewer, that can shows the NavMesh lines in addition to the map itself.
In the map viewer, press the ARROW KEYS to move slowly and SHIFT + ARROW KEYS to move faster. The HOME key centers the view on the (0,0) point.
The WHITE lines are blocking, the GRAY lines are passable by monsters.
The BLUE lines are portals in the NavMesh, the RED lines are NavMesh boundaries (no portals).

![MapViewer 1](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/MapView0.png)

![MapViewer 2](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/blob/main/WikiMedia/MapView1.png)