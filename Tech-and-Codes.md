# Tech

## Build and Extensions
* This game is build using Unity Engine version 2022.1.7f1
* New unity input system are using for player moments
* Unity Extension " INK " is used to create the dialogue system.
* Cinemachine ("Virtual Camera") for tracking player 



## Player

### Player build
* Rigid Body 2D set to kinematic
* Box Collider 2D
* New Unity Player Input
* Custom Sprite animations


### Player Movement
* Player movements are built using the new unity input system, allowing custom key binds
* Movements consists of 2D x and Y axis
* Movement Keys: W,A,S,D
* Diagonal movements with the combination of 2 keys
* E Key and Cursor are for interactions

## Dialogue System
* With the Ink extension, custom dialogue for any interactable game object can be easily implemented
* Custom dialogue are easily implemented with a simple drag and drop of the "inkJSON" file 
* Dialogue will be accompanied with multiple dialogue options for players to choose from

## NPC
### Build 
*  Box Collider 2D set as trigger
*  Custom sprite for each NPC
*  Different dialogue scenario for each NPC

### Features
* Most NPC are interactable game objects that are crucial to the story
* NPC contains a visual Cues, signaling players when they're in range of interactions
* Different dialogue option will affect the players relationship with each NPC

## Mini Games
* There are many minigames spread all over the levels
* Player must complete minigames to procced with the story
* The story's outcome will be influenced by players success or failure with each minigame

## UI

### Main Menu
* The main Menu contains only a play and quit button Semester 1
* Different menu option such as a save and load will be implemented in Semester 2
* Pause button are built within the main game

_Written by Alan

# **Tech Semester 2**

## New features

### Love Metre

* This new system is implement to change the direction of the game depending on the players decisions.
* Players can only fill up the bar with certain dialogues and they will not be given hints on which.
* If the bar is completely filled up, the player will loose the game.

### Save and Load System

* The save and load is the most challenging and crucial aspect of this game.
* This system is necessary for the Love metre to function with in this game.
* This system is also built for easy implementation for future features for the game.

### External Ink Function

* External ink function is a system that incorporate C-Sharp code into the ink dialogue system, allowing events to be triggered by dialogues
* The points system is one of the external features that can be triggered by interaction by dialogue triggers

### Future Development

* Although most the features are functional, they are poorly designed and hard to access. Therefore a major system polish is required for the longevity of this game
* This game currently lacks quite a bit for interactive gameplay, so implement more variety of minigame will keep things interesting.



- Written by Alan








