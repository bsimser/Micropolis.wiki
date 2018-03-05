This page describes the organization of the source code in Micropolis Unity. All code can be found in the Unity project under Assets/Micropolis/Scripts. 

There are three root folders that make up the source code for Micropolis.

## MicropolisCore

This contains the C# rewrite of the original C++ classes in Micropolis. It holds all of the game logic but none of the UI or system specific functions. There are no references to the Unity Engine in here. Messages are passed to the MicropolisEngine classes via C# delegates and events (formerly the generic callback system in the Python code). If you make any changes in here as to how the simulator works, fundamentally, then you should update the [[Inside the Simulator]] page (to keep things in sync).

## MicropolisEngine

This folder contains the MicropolisUnityEngine which inherits from the MicropolisGenericEngine which inherits from the main Micropolis class (in MicropolisCore). This mirrors the original MicropolisGtkEngine classes in the source release for Micropolis and contains generic functions that would be accessed through the MicropolisGame classes. Currently they hold things like game messages and notifications. We'll probably fold these down into a single class or get rid of them entirely, moving functionality into the MicropolisGame namespace.

## MicropolisGame

This folder contains the Unity game elements that interact with the UI, input, sound, and end users directly. This folder is the only one that contains classes inheriting from the Unity Engine MonoBehavior class and are attached to GameObjects in the game scene. Some of the core classes in this namespace are:
* GameManager - main driver for the game interface and links other managers together
* UiManager - interface between the Micropolis engine and the Unity UI elements in the scene
* SoundManager - receives messages from the Micropolis engine to play sounds and music
* TileManager - responsible for the main display of Unity Tile objects on a TileMap in the scene