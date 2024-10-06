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
* CanPlantAt(int theGridX, int theGridY, SeedType theSeedType) [returns PlantingReason] -> Checks if it can check at the wanted tile.

## Plant
All plant behavior is handled here.
* PlantInitialize(int theGridX, int theGridY, SeedType theSeedType, SeedType theImitaterType) -> Sets the values to new plant.
* FindTargetZombie(int theRow, PlantWeapon thePlantWeapon = PlantWeapon::WEAPON_PRIMARY) [returns Zombie*] -> Finds on the row a zombies that can be hit by the weapon.
* Fire(Zombie* theTargetZombie, int theRow, PlantWeapon thePlantWeapon = PlantWeapon::WEAPON_PRIMARY) -> Shoots a projectile to a zombie's position (if catapult or Cattail, else just shoots the projectile with no specific target).
* Die() -> Kills the plant.
* DoSpecial() -> Does the plant's special ability if it has one (ex: Cherry Bomb explosion).
* FindTargetAndFire(int theRow, PlantWeapon thePlantWeapon = PlantWeapon::WEAPON_PRIMARY) [returns bool] -> Tries to find a target and fire at it.

### Plant Definition:
* mSeedType [SeedType] -> The type of plant.
* mPlantImage [Image**] -> **(UNUSED IN FINAL GAME)**, Spritesheet of the plant, used during the betas.
* mReanimationType [ReanimationType] -> The reanimation of the plant.
* mPacketIndex [int] -> **(UNUSED IN FINAL GAME)** -> used to find the sprite of the seedpacket during the betas.
* mSeedCost [int] -> Cost of the plant in sun.
* mRefreshTime [int] -> Time until it refreshes the packet **(IN FRAMES)**
* mSubClass [PlantSubClass] -> Type of plant, shooter or normal.
* mLaunchRate [int] -> Time between shooting/producing sun.
* mPlantName [const SexyChar*] -> Name of the plant.