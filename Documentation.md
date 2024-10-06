# Classes
The Reconstruction has alot of classes, but you only need to know about for basic modding:
* Board
* Plant
* Zombie
* Griditem
* Challenge
* Reanimator
* LawnApp

For more advanced modding you have:
* Music
* Widgets: (GameSelectorScreen, NewOptionsScreen, etc)

There are some classes you should NOT touch unless you know what you are doing:
* SexyAppBase/SexyApp
* Widget/WidgetManager
* Rest of the SexyAppFramework, TodLib (**WITH EXCEPTIONS** (Reanimator and TodParticle) )

## Board
This is where all the main gameplay is happening.
### Backgrounds
These are the functions that handle backgrounds and events related to them.
* PickBackground() -> Chooses background based on: Adventure level, Current Minigame/Puzzle/Survival.
* LoadBackgroundImages() -> Loads the assets for the wanted background.
* DrawBackdrop(Graphics* g) -> Draws the background.
* DrawHouseDoorTop(Graphics* g) -> Draws the top of the game-over door.
* DrawHouseDoorBottom(Graphics* g) -> Draws the bottom of the game-over door.
* CanPlantAt(int theGridX, int theGridY, SeedType theSeedType) [returns PlantingReason]