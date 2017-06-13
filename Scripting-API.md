DRAFT

Duel 6 Scripting  - Experimantal feature
========================================
Scripting enables altering the behavior of the game during the gameplay - e.g. killing players, raising water on the map etc. 
To achieve the scripting feature the AngelScript language/library has been integrated to the game 
(see www.angelcode.com/angelscript/ for the documentation of the AngelScript language)

There are currently two types of scripts - per-map scripts aka Level Scripts and a global script aka Global Script

Level Scripts
=============
* searched for in the "levels/" directory, name corresponds with the map name - eg. duel_X.json -> duel_X.as
* Can implement these hooks:  

*Level Script hooks*
=======
### void mapLoaded([Level@](#level) level)
Called on map load  
params
* _level_ - current map
___

### void playerThink([Player@](#player)player, uint id)
Called sequentially fon each player every game tick   
params
* _player_ - the player
* _id_ - id of the player in the sequence (e.g. for 5 players this parameter holds values 0..4)
___ 
### void roundUpdate([Round@](#round) round, float elapsedTime, uint frame)
Called on each game tick in method Round::update()   
params
* _round_ - current round
* _elapsedTime_ - time elapsed since previous invocation of this method
* _frame_ - current tick number
___
### void roundStart([Round@](#round) round)
Called on round start  
params
* _round_ - current round
___

Global Script
=============
 - current location is "levels/global.as"
 - Can implement these hooks (same as for the level script):

*Global Script hooks*
=======
### void mapLoaded([Level@](#level) level)
Called on map load  
params
* _level_ - current map
___

### void playerThink([Player@](#player)player, uint id)
Called sequentially fon each player every game tick   
params
* _player_ - the player
* _id_ - id of the player in the sequence (e.g. for 5 players this parameter holds values 0..4)
___ 
### void roundUpdate([Round@](#round) round, float elapsedTime, uint frame)
Called on each game tick in method Round::update()   
params
* _round_ - current round
* _elapsedTime_ - time elapsed since previous invocation of this method
* _frame_ - current tick number
___
### void roundStart([Round@](#round) round)
Called on round start  
params
* _round_ - current round
___




Scripting public API
====================

## Globals:

    Console.print(string text) -- e.g. console.print('hello world ' + 42 + '!' + '\n')
    print(string text) -- prints to stdout


Types
=====
### World
#### void raiseWater()
#### void setLevelBlock(uint16 block, int x, int y)
#### int getPlayersAliveCount()
Returns number of players that are still alive.
___
### Level
#### void raiseWater()
#### int getWidth()
#### int getHeight()
#### bool isWater(int x, int y)
#### bool isWall(int x, int y, bool outside)
#### bool isWall(float x, float y, bool outside)
___
### Person	
#### string getName()
___
### Vector
#### float x
#### float y
___
### enum Orientation  {Left, Right}
___
### Player
#### [Orientation](#orientation) getOrientation()
#### [Vector](#vector) position
#### uint ammo
#### float life

#### bool isOnElevator()
#### void die()
#### bool isDoubleJumping()
#### [Person](#person) getPerson()

`see flags below`  
#### bool hasFlag(uint flag)
#### void setFlag(uint flag)
#### void unsetFlag(uint flag)
	
`see controls below`  
#### bool hasControlOn(uint8 flag)
#### void setControl(uint8 flag)
#### void unsetControl(uint8 flag)
___
### Round
#### float getremainingYouAreHere()
returns remaining time of the invulnerability at the start of the round
#### int getRoundNumber()
___
#### [World @](#world) getWorld()
returns so-called handle to the current World  object  
usage e.g.  
`World @ currentWorld = Round.getWorld();`  
___
### Sample
A sound sample
#### void play()
___
### Sound 
Utility class responsible for loading sound samples.  
An instance is accessible through the global SOUND variable. 
#### [Sample](#sample) loadsample(string fileName)
example:  
`Sample s = SOUND.loadSample('sound/game/game-over.wav');`  
___

Player Flags & Controls constants
=================================================================================================================
note: these are not globally defined you can copy & paste them into your script  
#### Controls flags
  for [Player](#player) [hasControlOn](#bool-hascontrolonuint8-flag), [setControl](#void-setcontroluint8-flag), [unsetControl](#void-unsetcontroluint8-flag)

	uint8 Left   = 0b00000001;
	uint8 Right  = 0b00000010;
	uint8 Up     = 0b00000100;
	uint8 Down   = 0b00001000;
	uint8 Fire   = 0b00010000;
	uint8 Pick   = 0b00100000;
	uint8 Status = 0b01000000;

#### Flags
for [Player](#player) [hasFlag](#bool-hasflaguint-flag), [setFlag](#void-setflaguint-flag) , [unsetFlag](#void-unsetflaguint-flag) (note: [setFlag](#void-setflaguint-flag)/[unsetFlag](#void-unsetflaguint-flag) might not work in cases the game overwrites them internally)

	uint FlagDead               = 0x01;
	uint FlagPick               = 0x02;
	uint FlagKnee               = 0x04;
	uint FlagLying              = 0x08;
	uint FlagMoveDown           = 0x10;
	uint FlagMoveLeft           = 0x40;
	uint FlagMoveRight          = 0x80;
	uint FlagMoveUp             = 0x100;
	uint FlagHasGun             = 0x200;
	uint FlagGhost              = 0x400;
	uint FlagDoubleJumpDebounce = 0x800;
	uint FlagDoubleJump         = 0x1000;
	