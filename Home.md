Welcome to the Custom-ZDoom-PathFinding wiki!
This applications shows how to implement a simple navigation mesh in ZDoom, using its scripting engine.
The navigation mesh is a simple text file, that contains basic commands; I wanted to keep them simple and similar to the IQE commands, in order to be easy and fast to use. The navmesh can be created by a specific application written in C#.
The ZScript code responsible for the management of the navmesh is custom, and I tried to keep it as simple as possible; the actor definitions actually use the great work of Inkoalawetrust's [KAI](https://github.com/inkoalawetrust/KAI) library, because it works much better than the standard routines.
The following topics describes the use of this mod.

[The navigation mesh](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/wiki/The-navigation-mesh)

[The navmesh generator application](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/wiki/The-navmesh-generator-application)

[The ZScript module](https://github.com/StefanoP85/Custom-ZDoom-PathFinding/wiki/The-ZScript-module)

Example video.

[![Custom-ZDoom-PathFinding](https://img.youtube.com/vi/Qg_9Pd9ogrI/0.jpg)](https://www.youtube.com/watch?v=Qg_9Pd9ogrI "Custom ZDoom PathFinding")