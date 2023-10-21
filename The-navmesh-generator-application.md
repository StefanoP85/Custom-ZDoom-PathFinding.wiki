# The navmesh generator application
The generator application is written in C# and consists of the following modules.

**Archives.cs** contains the code to parse WAD and PK3 files, and also TEXTMAP data from a simple TXT file.
**Builder.cs** contains the navmesh generation functions, including the **triangulation by ear clipping** and the **Hertel-Mehlhorn algorithm**.
**Parsers.cs** contains a very simple text parsers for the TEXTMAP data.