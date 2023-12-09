## Objective
The objective of the Minimum Verifiable Fun (MVF) stage of development is to implement the most basic set of features for pawn interaction and crafting to enable experimentation with other aspects of game play in pursuit of allowing people (include ourselves) to have a good time playing the game.

## Phase 1 - Basic resource gathering
See the [v0.1.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.1.0) release for the playable version and source code of this phase!
### Stories
As a player, I want to be able to assign pawns to work on gathering resources so that I can use the resources to build other objects
### Wireframe
![Phase 1 Wireframe](https://github.com/cosmic-canopy-studio/rimpocalypse/assets/1320320/a42e64f1-57fc-40d1-a8b3-b36a164efbc4)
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
See the [v0.2.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.2.0) release for the playable version and source code of this phase!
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
See the [v0.3.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.3.0) release for the playable version and source code of this phase!
### Stories

1. As a player, I want to be able to gather resources by scavenging loose items (such as wood and stone), so I can craft simple tools to aid in more complex gathering and crafting.

1. As a player, I want to be able to craft simple tools that can be equipped to used while gathering and crafting.

1. As a player, I want to be able to use tools to speed up resources gathering.

### Tasks
* Create wood and stone world objects that can be selected to instruct the pawn to move to and pick up the item
* Add crafting menu to top level menu
  * Add hammer and axe recipe
* Implement tool effect logic  
  * Axe double work output for pawn at trees

## Phase 4 - Advanced Crafting
See the [v0.4.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.4.0) release for the playable version and source code of this phase!
### Stories

1. As a player, I want to be able to select the output of the crafting station from a menu of choices based on currently available options in order to craft more advanced objects.

1. As a player, I want to be able to craft complex recipes that require tools in addition to resources to craft.

### Tasks
* Implement tool effect logic  
  * Hammer becomes a requirement for building the bed at the craft station
* Select craft for crafting table menu scene
  * Display options of craftable objects at building, as well as input resources, required tool(s), and labor costs
  * Working at crafting table creates item instances


## Phase 5 - Simple construction
See the [v0.5.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.5.0) release for the playable version and source code of this phase!
### Stories
1. As a player, I want to be able to construct world objects such as walls, beds, and crafting stations to allow me to build a base that provides for pawn needs and enables more complex crafts

### Tasks
* Create object placement work flow
  * Remove static crafting table instance

## Phase 6 - Basic Task Management
See the [v0.6.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.6.0) release for the playable version and source code of this phase!
### Stories

1. As a player, I want to be able to queue crafts for my pawn so that it will craft them in order.

2. As a player, I want to be able to cancel queued crafts and reclaim the resources assigned to the craft.

### Tasks
* Create crafting queues for sequential crafting
* Create cancel queue item function

## Phase 7 - Basic inventory
See the [v0.7.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.7.0) release for the playable version and source code of this phase!
### Stories
1. As a player, I want to be able to manage my pawn's inventory to manage a limited amount of space and see more info about items.

### Tasks
1. Create inventory menu
1. Create item description / details tooltip
1. Create item drop interaction

## Phase 8 - Basic needs
See the [v0.8.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.8.0) release for the playable version and source code of this phase!
### Stories
1. As a player, I want to be able to see my pawn's basic needs (i.e. hunger) so that I can manage them appropriately.

1. As a player, I want to be able to ordering them to eat so that my pawns can have their needs met and continue to function.

### Tasks
1. Create need system for hunger
1. Create need UI window
1. Create need fulfillment items (food)

## Phase 9 - Sound and Music
See the [v0.9.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.9.0) release for the playable version and source code of this phase!

Add some audio effects and a simple sound track
### Stories
1. As a player, I want sound effects that emphasize the actions I'm performing

1. As a player, I want music that suits the mood of the game (initially light hearted and optimistic)

### Tasks
1. Add sound effects for walking, gathering (chopping) and crafting (hammering)
1. Add simple soundtrack


## Phase 10 - Animation & VFX
### Stories
1. As a player, I want simple character animations to create more immersion

1. As a player, I want visual effects that emphasize my actions, such as visually interesting highlights and VFX that complements actions
### Tasks
1. Add animations for actions (walking, acting)
1. Add VFX for menu item selection


## Phase 11 - Title Screen & Options menu
### Stories
1. As a player, I want a title screen that helps set the tone for the experience
2. As a player, I want to be able to modify game options (resolution, UI size, sound, music) via a menu


## Phase 12 - Keyboard & Controller support
### Stories
1. As a player, I want to be able to use the keyboard as well as the mouse to control the game.
2. As a player, I want to be able to use a controller to play the game.


## Phase 13 - On-screen Help & Help Menu
### Stories
1. As a player, I want an on screen help system to inform / remind me of how different game systems work.
2. As a player, I want a menu screen that describes how different game mechanics works.


## Phase 14 - Intro / Tutorial
This will provide a players with a quick overview of the game mechanics, done so via story, taking them through a few basic tasks.
### Stories
1. As a player, I want simple guidance on how to play the game that unfolds as part of a simple story line


## Phase 15 - Publish demo to itch.io
### Stories
1. As a player, I want to be able to find and play the game on itch.io

## Deferred - Equipment system
A drag and drop, Diablo-ish style equipment system, allowing players to equip different types of gear to specialize for tasks (currently items are used directly from inventory). This could also include backbacks to enhance inventory capacity, boots to increase movement speed, etc.

## Deferred - Basic AI
This will be considered as one of the first post MVF feature experiments. The initial game play will focus on direct control (to be called "Hero mode"), with automated control coming later, potentially as an unlock.
### Stories
1. As a player, I want to be able to queue tasks and have my pawn execute them in order.
1. As a player, I want to be able to set priorities of high level tasks, and have them generate tasks for themselves dynamically
1. As a player, I want to indirectly provide for my pawns needs, providing a place to eat and AI priority to use it as needed.

### Tasks
* Create manual task queue to assign tasks to pawn
* Create priority system to chose next task when idle
* Create resource targets for pawns to gather until reached

## Deferred - Advanced Construction
This will allow for more detailed base planning and building. The initial game play will retain the craft and place system.
### Stories
1. As a player, I want to be able to lay down building blueprints without having to build the item in advance, instead paying the resource cost at the time of construction

1. As a player, I want to be able to create inventory stockpiles to allow for the centralization of resources for use in other tasks.

### Tasks

* Allow building blueprints without resources
  * Resources consumed in initiation of build
* Create inventory objects that can hold items, such as chests

## Conclusion of MVF feature implementation
As stated in the objective, we believe this feature list provides us with a basic set of systems that we can experiment in testing additional features or variations of settings with.

## Follow-up tasks (QoL/ Tech debt)
### Phase 1
- [x] Add work progress bar on work object - Addressed in [v0.2.1](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.2.1)
- [ ] Add work completed / resources added animation
- [x] Move selected highlight logic from code to animation - Addressed in [v0.2.1](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.2.1)
### Phase 2
- [x] Create move_to function for pawn to move to work site - Addressed in [v0.2.1](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.2.1)
- [x] Buildings derive from common work object (tree, crafting spot) - Addressed in [v0.5.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.5.0)
### Phase 3
- [ ] Simple proc-gen for terrain (i.e. trees, sticks, rocks, etc)
- [x] Clean up crafting menu node hierarchy & fix responsiveness to child scene sizing - Addressed in [v0.6.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.6.0)
- [x] Dynamically / automatically refresh recipe requirement fulfillment - Addressed in [v0.6.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.6.0)
### Phase 4
- [ ] Animate progress bar (slowly fade to hide when not used, animate increase)
- [x] Integrate craft processing delta time and effort - Addressed in [v0.5.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.5.0)
- [x] Refactor player work timer to make non-production tasks more responsive - Addressed in [v0.6.0](https://github.com/cosmic-canopy-studio/rimpocalypse/releases/tag/v0.6.0)
### Phase 5
- [ ] Fix ghost placement positions for non-standard (16x16) sized objects
- [ ] Subtract collision polygons from navigation mesh ([feature](https://github.com/godotengine/godot/pull/80796) anticipated in Godot 4.2)
- [ ] Implement right mouse button for deselect object placement
### Phase 6
- [ ] Fix object offsets (center of tree offset causes undesirable navigation issues)
- [ ] Add crafting spot menu closure upon moving
- [ ] Clean up menu item styling - Add all styles to theme rather than use them as overrides
- [ ] Add pause function for craft queue to pause all crafting until resumed
- [ ] Add suspend function for craft queue items to skip them until un-suspended
- [ ] Add functionality to increase/decrease priority of queue items
### Phase 7
- [ ] Clicking outside of windows should close them
- [ ] Fix build menu responsiveness / implement state chart
- [ ] Allow a dropped item to contain a quantity (i.e. one *or more*)
- [ ] Implement phantom-camera add-on for better camera feel
- [ ] Fix collision handling for clicks (currently selects all overlapping bodies for dropped items)
### Phase 10
- [ ] Handle inventory full / item overflow