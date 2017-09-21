This project has been setup up to be like an open source software project and as such certain tools and proccesses we use aren't necessary / might break down as we get further, on the other hand it will teach useful skills and could turn out very interesting!

# Getting Started

If you want to start working on a project already created on GitHub you can just clone or fork the repository and start from step 3.

1. Create a git repository

This is always my go-to place when I start a project. Git is very good to know for any collabrative programming project. Ther are a lot of great sources on version control, so we won't cover it here. If you are just starting game development use whatever you can make work: Google Drive, Dropbox, Email. If you can make it work, go for it, and then you might learn the pros and cons and decide to learn something new.  


2. Setup file structure

It is important to organize files

> we are organizing our files into two main folders `assets` which store any source files by artists (`assets/art`), composers (`assets/music`), etc. and `game` which is the Godot project folder and contains all files being used in the game.

In Godot, we organize out files into:  
art   
scene (for scenes that aren't meant to be used for instancing)  
scene/instance (this is similar to unity's prefabs)  
script   
resource (for font, sound, etc files imported into godot)  


3. Create Godot project

Open Godot create a new project and select your `game` folder and name your project

> As soon as you open your project is a good time to set-up project settings if you know what you need for your game (if not maybe you should read the [design](design) tutorial)  

If you copied a existing project, you should select `Import` and select the folder that `engine.cfg` is in. (In our case that would be `SpaceProject/game`)  


4. Start!

You should already have your game desiged before you start developing. Just starting will end up in spaghetti code and loss of direction, also if you are working in a group, it will be very difficult to make a cohesive project and connect each other's pieces.  

[Next Page.](Godot)
