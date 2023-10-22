## Phase 1 - Basic resource gathering
See the [v0.1.0](https://github.com/cosmic-canopy-studio/rimidle/releases/tag/v0.1.0) release for the playable version and source code of this phase!
### Stories
As a player, I want to be able to assign pawns to work on gathering resources so that I can use the resources to build other objects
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

![Phase 1 Wireframe](https://github.com/cosmic-canopy-studio/rimidle/assets/1320320/a42e64f1-57fc-40d1-a8b3-b36a164efbc4)



## Phase 2 - Basic crafting
### Stories
As a player, I want to be able to build objects in order to unlock additional crafting and work options
### Tasks
* Create build menu scene
	* Build menu shows current options as buttons
		* Each option has a cost, is greyed out if not met
	* Clicking a button deducts the resource cost and creates an instance of the building in the main scene
* Building scene
	* Derives from same work object as tree
	* Instances created upon building
* Select craft
	* Display options of craftable objects at building, as well as input and labor costs
* Assign pawn to work at building
	* Inputs resources
	* Labor counter
	* Outputs selected item

## Follow-up tasks (QoL/ Tech debt)
### Phase 1
* Add global activity timer (currently local to pawn)
* Add work progress bar on work object
	* Add work completed / resources added animation
* Create common ancestor for pawn & tree to handle duplicative properties for later scale

