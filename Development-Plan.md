# Plan for developing Micropolis for Unity

This page outlines the plan for development ideas for the main Micropolis codebase and lists features, resources, and changes that are in progress or planned.

First order of business is to get all C++ code from the original MicropolisCore rewritten in C# and hooked up in Unity (about 90% done) with the following core features:
* ~~Basic display (using Unity's TileMap engine, Unity Sprites, and the original graphics)~~
* ~~Ability to load a saved city (from the original "cities" folder)~~
* Ability to select a saved city to load
* ~~Ability to load a scenario (Tokyo, Hamburg, Detroit, etc.)~~
* Ability to select a scenario to load
* ~~Generate a random city~~
* Save a city for later loading
* ~~Navigate around the view with the keyboard (pan)~~
* ~~Navigate around the view with the mouse (pan)~~
* ~~Zoom in and out of the map with the keyboard~~
* ~~Zoom in and out of the map with the mouse~~
* ~~Animated tiles (using the original animation tables from the game)~~
* Sprites (Planes, trains, and automobiles and monsters oh my!)
* ~~Basic UI using Unity UI (text messages, debug, nothing fancy)~~
* ~~Loading of graphic tilesets (wild west, classic, etc.) from the original system~~
* Select a graphic tileset to load from within the game

**TODO**

After the initial code is all brought over here's the plan for transforming the code into something more manageable. The original C++ code was good but a) lives in a single giant Micropolis class and b) has a lot of funky stuff that's C++ language specific (like defines, macros, pointers and memory allocation, etc.). So now with a working version of the code, it's time to get to work.

* Review the C# code and fill in gaps from original TCL/Tk C code that were missing in the C++ code (or unexplained or changed)
* Create a playable user interface using the Unity UI controls (look at SimCity 4/5, City:Skylines, etc. for inspiration)
* Add Pie menus for build tools (see https://www.youtube.com/watch?v=WzQdc2rAdZc) and hook build tools up to be functional
* Startup scene (or panel) for choosing scenario, loading old city, or generating city (similar to the Micropolis X11 splash window but done in Unity UI)

At this point we'll have a 1.0 release (or a 0.1 release if you prefer) and be able to move onto fun stuff.

**Short(ish) term plans**

* Cleanup code and get rid of redundant or dead code. Document anything that needs it.
* Build an installer using Squirrel so people can install and run the application with little effort (and keep it up to date).
* Refactor the entire codebase, rename functions and variables (currently uses Camel case based on the original code, prefer to use Pascal case), and generally make it more aligned to C# rather than C++ naming standards.
* Public/private fixups. Internal variables and public and most methods should be marked as private.
* Splitting of the Micropolis "GOD" class. Current build uses a single class for everything, figure out what makes sense (for example put all traffic functions in a class called Traffic) and call everything from a Micropolis class that represents the core engine.

**Long term plan for Micropolis Unity**

* Get rid of all those damn SHORTS! This is 2018, change everything to an int (and maybe a long if really needed) and get rid of all the damn casts in the code. They're just plain ugly and lead to a lot of really ugly code right now.
* Internationalization (look for volunteers to do translations)
* Extended graphics packs (go beyond the original set offered)
* Documentation and ideas (full documentation on building, modifying, and using the system) based on the following:
  * https://github.com/SimHacker/micropolis/blob/wiki/UserReference.md 
  * https://github.com/SimHacker/micropolis/blob/wiki/Tutorial.md
  * https://github.com/SimHacker/micropolis/blob/wiki/Localization.md
  * https://github.com/SimHacker/micropolis/blob/wiki/Introduction.md
  * https://github.com/SimHacker/micropolis/blob/wiki/DevelopmentPlan.md
  * https://github.com/SimHacker/micropolis/blob/wiki/CodingStyle.md
  * https://github.com/SimHacker/micropolis/blob/wiki/Assets.md
* Multiplayer (sharing cities, being able to build with friends, etc.)
* Extended features like universities, college, research trees (to unlock other new building types), etc.
* New disasters (zombie attack, meteor crash, etc.)

**Crazy (but cool?) ideas**

* Allow players to use the bulldozer tool to drive around the map, crushing things in your path!
* Programmable interface (via C#) to build your own bots that can create, populate, run, or destroy cities (like the old 'C' robots where they could battle each other). Best bot wins.
* Public scoreboards and achievements for best cities, fastest builds, longest runs, etc.
