## Overview
The goal is to implement the most basic set of features for pawn interaction and crafting to enable experimentation with other aspects of game play in pursuit of enabling people (include ourselves) to have a good time.

## Phase 1 - Basic resource gathering
See the [v0.1.0](https://github.com/cosmic-canopy-studio/rimidle/releases/tag/v0.1.0) release for the playable version and source code of this phase!
### Stories
As a player, I want to be able to assign pawns to work on gathering resources so that I can use the resources to build other objects
### Wireframe
![Phase 1 Wireframe](https://github.com/cosmic-canopy-studio/rimidle/assets/1320320/a42e64f1-57fc-40d1-a8b3-b36a164efbc4)
### Tasks
* Create Tree scene
	* Tree is visible on screen. 
	* Can be clicked.
* Create Pawn scene
	* Pawn is visible on screen.
	* Can be selected
* Assign Pawn to work at tree (Select pawn, click tree)
	* Passive wood gain
	* Wood amount is visible on HUD


## Phase 2 - Basic crafting
See the [v0.2.0](https://github.com/cosmic-canopy-studio/rimidle/releases/tag/v0.2.0) release for the playable version and source code of this phase!
### Stories
1. As a player, I want to be able to build world objects (i.e. buildings or furniture) in order to unlock additional crafting and work options

1. As a player, I want to be able to assign my pawn to work at a crafting station in order to produce new objects from existing resources.

### Tasks
* Create build menu scene
	* Build menu shows current options as buttons
		* Each option has a cost, is greyed out if not met
	* Clicking a button deducts the resource cost and creates an instance of the building in the main scene
* Crafting table building scene
	* Labor counter for building work progress
* Assign pawn to work at building
	* Initial work builds building
	* Inputs resources when crafting
		* Warns if insufficient resources are available
	* Outputs selected item

## Phase 3 - Advanced Gathering

### Stories

1. As a player, I want to be able to gather resources by scavenging loose items (such as sticks and rocks), so I can craft simple tools to aid in more complex gathering and crafting.

1. As a player, I want to be able to craft simple tools that can be equipped to used while gathering and crafting.

1. As a player, I want to be able to use tools to speed up resources gathering and gather advanced resources that cannot be gathered without tools so that I can craft more complex recipes.

## Phase 4 - Advanced Crafting
### Stories

1. As a player, I want to be able to select the output of the crafting station from a menu of choices based on currently available options in order to craft more advanced objects.

1. As a player, I want to be able to craft complex recipes that require tools in addition to resources to craft.

### Tasks
* Select craft for crafting table menu scene
	* Display options of craftable objects at building, as well as input resources, required tool(s), and labor costs
	* Working at crafting table creates item instances

## Phase 5 - Basic Pawn AI
### Stories

1. As a player, I want to be able to assign priorities to my pawn so that it will perform tasks automatically.

1. As a player, I want to be able to manually queue tasks for my pawn so that it will perform the tasks in order.

## Follow-up tasks (QoL/ Tech debt)
### Phase 1
- [ ] Add global activity timer (currently local to pawn)
- [x] Add work progress bar on work object
- [ ] Add work completed / resources added animation
- [ ] Create common ancestor for pawn & tree to handle duplicative properties for later scale
- [x] Move selected highlight logic from code to animation
### Phase 2
- [x] Create move_to function for pawn to move to work site
- [ ] Buildings derive from common work object (tree, crafting spot)
- [ ] Animate resource addition and deduction

