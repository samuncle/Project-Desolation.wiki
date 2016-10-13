Description of the folder/file structure of this project.

* global (global variables and states)
* gui (anything related to gui/hud)
* IMPORT (junk folder used for importing 3D scenes)
* player (anything related to the player including camera, attr, models, controls, etc.)
* system (any functions or scripts used across the game, including animations)
* world (world items including models, characters, props ... i.e. anything not controlled by the player) No scripting here (we might separate in the future data from the code because Github isn't very friendly with big files).
* media (contain all blends, original texture files, etc)

All assets included in game must have their .blend included so we can re export if needed