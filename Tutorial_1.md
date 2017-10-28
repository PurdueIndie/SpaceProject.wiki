# Part 1

We are going to start slow and explain some basics on how to create a player character that we can control and some options we have in an engine such as Godot.

## Movement options

1. Sprite Position

This is the simplest form of movement we can achieve, but also the least powerful. A 'Sprite' is simply an image that you can draw to the screen. The screen has an origin in the top-left that is location (0, 0) and counts upwards on each axis as you go down and right. When you place a sprite in the scene in Godot, you can give it a position. To /move/ that sprite we just need to change the position, and if you change the position in small enough increments each frame at 30+ fps it will look like smooth motion.  

- Drag the image of our character onto the main view where you can see the background
- In the inspector you can see it gives is a position in the form (x, y)
- To move the sprite we are going to select the sprite in the hierarchy and click the add script button.
- in the process function add `set_pos(get_pos() + 1)`
- click Play

2. KinematicBody2D

This method uses the physics engine of Godot, but only to detect collisions not for movement. This is usually the preferred method (at least for players) as it simplifies collisions in your game, but gives you precise control over the object still

3. RigidBody2D

This method uses full physics interactions, which means to move a RigidBody you have to use forces, which simulate physics, but are imprecise. Use this only as needed.  

