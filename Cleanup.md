The initial rush just occurred and I didn't really paid attention what was included. I honestly think we should do a clean up and avoid importing tons of stuff not necessarily useful to the project.

The project already takes 317 Mb which is enormous, for reference I have a small project to test various stuff and I got only 55 Mb

1. The folder structure is a bit messy and prone to problem in the future especially if we want to release a HD version
2. We should only include useful things for the project, not random things in hope it will be useful later
3. I have some experience in project management since I'm one of the main artist of SuperTuxKart and I suggest to take a similar approach.
4) It's important to separate all assets/objects/texture from the rest because github doesn't like huge files especially texture files and meshs data. In the future we might have to move the data to a dropbox or something similar.

Here is my proposal

Structure for the project:

* scripts/ (all .gd files go here)
* gui/hud (things related to the gui, like icons, fonts)
* world (all scenes like the levels, the player, etc, no assets)
* assets (the same tree structure as media, but for the engine, all textures, objects, items, characters goes here)
* media (all the sources files that are located in assets, like blends, gimp files, everything used to create the items)

I'm not sure if you will accept my cleanup but I really think it's important for the project. If in media we keep all files originals then we can easily rexport them to full HD resolution or use a script to scale them down in /assets