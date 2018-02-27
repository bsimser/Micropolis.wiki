# Plan for developing Micropolis for Unity

First, get all C++ code from the original MicropolisCore rewritten in C# and hooked up in Unity with a basic display, ability to load or generate a city, and navigate around with the mouse/keyboard.

TODO:

* Review C# code and fill in gaps from original TCL/Tk C code that were missing in the C++ code
* Better UI in Unity (look at SimCity 4/5, City:Skylines, etc. for inspiration)
* Pie menus for build tools (see https://www.youtube.com/watch?v=WzQdc2rAdZc)
* Startup scene (or panel) for choosing scenario, loading old city, or generating city

Long term plan for Micropolis Unity:

* Cleanup code and get rid of redundant or dead code
* Rename functions and variables (currently uses Camel case based on the original code, prefer to use Pascal case)
* Public/private fixups. Internal variables and public and most methods should be marked as private.
* Splitting of the Micropolis "GOD" class. Current build uses a single class for everything, figure out what makes sense (for example put all traffic functions in a class called Traffic) and call everything from a Micropolis class that represents the core engine.
* Internationalization (look for volunteers to do translations)
* Extended graphics packs (go beyond the original set offered)
* Documentation (full documentation on building, modifying, and using the system)
* Multiplayer (sharing cities, being able to build with friends, etc.)
