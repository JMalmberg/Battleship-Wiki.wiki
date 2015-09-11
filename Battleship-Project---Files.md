# **Battleship Files**

**Battleships - Main folder**
build.sh - Builds the program for the user
clean.sh - Fixes any errors and cleans the files 
run.sh - Runs the game to be allowed it to be used after the user has built it using build.sh
contributors.txt - People who worked on the game
README.md - Instructions on system requirements and steps on getting the game to run.

**Resources - Folder in Battleships**
highscores.txt - Contains all the highscores of the game
Swingame.icns - Used in MAC OS for Icons
Swingame - Icon image for swingame

**Animations - Folder in Resources**
splash.txt - Instruction for game on how to use explosion and splash graphics 
startup.txt - Instructions for game on what to play when game starts which is the Swingame splash screen

**Bundles - Folder in Resources**
FileDialog.txt
splash.txt - Loads all the resources for the splash screen

**Fonts - Folder in Resources**
arial, cour, ffaccess, maven_pro_regular - Font files used in the game

**Images - Folder in Resources**
deploy, deploy.button.hl, deploy_dir_button_horriz, deploy_dir_button_vert, deploy_play_button, deploy_randomize_button, discover, explosion, fdFile, fdFolder, FileDialog_Active, FileDialog_Background, FileDialog_Inactive, FileDialog_Scroll, FileDialog_ScrollSmall, loader_empty, loader_full, main_page, ship_deploy_horriz_1, ship_deploy_horriz_3, ship_deploy_horriz_4, ship_deploy_horriz_5, ship_deploy_vert_1, ship_deploy_vert_2, ship_deploy_vert_3, ship_deploy_vert_4, ship_deploy_vert_5, splash, SplashBack, SwinBurne, SwinGameAni - Contains every image in the game

**Panels - Folder in Resources**
FileDialog.txt - Instructions for the game on how to load the different panels

**Sounds - Folder in Resources **
error, hit, horrordrone, lose, sink, SwinGameStart, SwinGameStart, watershot, winner - Sound files used in the game.

**Src - Folder in Battleships** 
- Base code for how the game runs that isn't related to model objects like Game Logic, HighScores and whats happening in the game
DeploymentController.vb
DiscoveryController.vb
EndingGameController.vb
GameController.vb
GameLogic.vb 
GameResources.vb
GameState.vb
HighScoreController.vb 
MenuController.vb 
UnitilityFunctions.vb

**Model** - Folder in Resources - All the game code related to the model objects like AI, Ships and player involvement. 
AIHardPlayer.vb
AIMediumPlayer.vb
AIOption.vb
AIPlayer.vb
AttackResult.vb
BattleShipsGame.vb
Direction.vb
ISeaGrid.vb
Player.vb
ResultOfAttacks.vb 
SeaGrid.vb
SeaGridAdapter.vb
Ship.vb
ShipName.vb
Tile.vb
TileView.vb


