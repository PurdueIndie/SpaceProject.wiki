This is a guide on how we are structuring our godot project

## Scenes

Scenes are the base to Godot and and you can instance scenes similar to prefabs in Unity.  
Because of how they work Godot has an unique structure to other typical programming patterns. This guide will describe the standards we use in our game.

### Root

The root node of every **scene** we make will be a standard Node with the name of that scene. This will have a script attached (in the script folder) that is the interface to communicate with other scenes.  

On top of this we have the 'main' scene (the one that loads first) be called `main.tscn` and it has a script with vaiables to the `ui` scene and the `game` scene. This allows global access to these nodes with the function `get_node("/root/main").get_ui()` and `get_node("/root/main").get_game()`  

The `game` scene will contain functions for global variables, etc. The `ui` scene will have functions for changing the ui.  

> Making it so that everything only communicates with functions allows you to make changes to how a scene works internally but not affect the rest of the game  

This allows us to create an API documentation with every scene to see how they can interact.  

[Next Page.](Code\ Style\ Guide)

