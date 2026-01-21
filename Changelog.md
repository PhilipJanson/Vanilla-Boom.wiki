```
Version 2.1.4.1
---------------
Fixed:
- Server crash on start

Version 2.1.4.0
---------------
Updated mod to 1.21.1
Added:
- Copper Bars blocks
- Easel painting recipes for all new painting variants
Fixed:
- Rain Detector block rendering issues
- Gold Bars wrong block model
- Creative menu sorting

Version 2.1.3.0
---------------
Updated mod to 1.20.6
Notes:
- Creative menu sorting is broken in 1.20.6. Sorting will be fixed in 1.21
Added:
- NeoForge version checker
- Missing minecraft tags
- Missing common tags
- Missing mod tags
- Missing furnace fuels
- Missing composter items
Modified:
- Easel blocks stores the dyes, canvas and selected index when the menu is closed
- Easel menus display ingedients for all paintings in their tooltips.
- Paintings crafted by the Easel or placed with the specific painting variant item now drops their variant sensitive items when broken.
- Recipe format for painting recipes
- Recipes for Bone and Wither Bone Blocks
- Moved all Forge/Neoforge tags to the common directory
- Loot tables modifiers injected with GLMs are now in the vanillaboom/loot_tables/modifiers directory
- Furnace fuels and Composter items are no longer hardcoded and can be modified with data packs
Fixed:
- Easel Block menu crashes
- Wither Bone Meal not producing particle effects and sound when in dispenser
- Wither Bone Meal not producing particle effects and sound for other players than the user

Version 2.1.2.0
---------------
Updated mod to 1.20.4
Removed:
- Bedrock variant loot tables

Version 2.1.1.0
---------------
Changed modloader to NeoForge
Updated mod to 1.20.2
Fixed:
- Result count in painting recipes are ignored
- Recipe list wrongly updating in Easel

Version 2.1.0.1
---------------
Fixed:
- Server crash on start

Version 2.1.0.0
---------------
Updated mod to 1.20.1
Added:
- Cherry Bookshelf, Ladder, Stair, Slab, Fence and Fence Gate variants
Modified:
- Moved modified loot table locations
- Easel crafting recipe
Fixed:
- Fishing loot modifier not working causing empty fishing results
- Wrong dust colors for Bone Sand, Wither Bone Sand, Sugar and Blaze Powder Block

Version 1.8.6.0
---------------
Updated License for Mod
Added:
- Easel
- Crafting system for Painting variants
- Chili Plant, Seeds and Chili
- Peony and Lilac flowers
- Withered Vines
- Mangrove Bookshelf, Ladder, Stair, Slab, Fence and Fence Gate variants
- Village farm structures for Tomato, Chili and Rice
- Shears behavior for Rose Bush, Peony and Lilac
- Wither Bone Meal behavior for Grass, Ferns and Vines
- Dispenser behavior for Wither Bone Meal
- Canvas crafting recipe
- Tag for prismarine_arrow_hurts_extra_types
- JEI Integration
Removed:
- All Chiseled Stair, Slab and Wall variants
- Hydro Rock Stair, Slab and Wall variants
- Infernal Rock Stair, Slab and Wall variants
- Red Netherack Pillar
- Painting variant items
- Roses from world generation
Modified:
- Tomato Plants are now two blocks tall
- Tomato Plants now require a trellis to grow
- Tomato, Chili and Rice Seeds can now be acquired through Wandering Traders
- Tuna, Pike, Perch and Eel Buckets can now be acquired through Fisherman Villagers
- Tomato, Chili and Rice can now be sold to Farmer Villagers
- Renamed Rice Seeds to Rice Grains
- Renamed Cooked Egg to Fried Egg
- Particle effect for Wither Bone Meal
- Sound effect for Wither Bone Meal
Retextured:
- All Bookshelf variants
- Obsidian Bricks, Obsidian Pillar, Chiseled Obsidian
- Cracked Red Nether Bricks, Chiseled Red Nether Bricks
- Fried Egg
Fixed:
- Prismarine Arrows not doing extra damage
- Missing categories in recipe jsons
- Creative Menu sorting
- Wither Bone Block not in Creative Menu
- Black Stained Soul Glass block model
- Unnecessary tag jsons

Version 1.8.5.0
---------------
Modified:
- Slime Balls are now removed from Pistons using Axes, not Shovels
Fixed:
- Wither Bone Meal caused client de-synchronization
- Soup Items having the wrong stack size

Version 1.8.4.0
---------------
Ported 1.8.5.0 bugfix to 1.19.3

Version 1.8.3.0
---------------
Ported 1.8.5.0 bugfix to 1.19.2

Version 1.8.2.2
---------------
Updated mod to 1.19.4

Version 1.8.2.1
---------------
Updated mod to 1.19.3
Modified:
- All items and blocks now use the vanilla creative tabs
- World gen is now done through data packs
- Tweaked generation settings

Version 1.8.2.0
---------------
Updated mod to 1.19.2
Removed:
- World gen settings from the config file
Modified:
- World gen is now done through Biome Modifiers
Fixed:
- Global Loot Modifiers not being generated with Data Generators
- Fish not generating naturally in the world

Version 1.8.1.0
---------------
Updated mod to 1.18
Removed:
- Client side config
Modified:
- Tweaked generation settings
Fixed:
- Formatting in config file

Version 1.8.0.2
---------------
Fixed:
- Spruce Leaves not dropping Pine Cones
- Wrong colors on Spawn Eggs

Version 1.8.0.1
---------------
Removed:
- Unused textures
Fixed:
- Perch and Tuna Spawn Eggs spawning wrong entity

Version 1.8.0.0
---------------
Updated mod to 1.17
Added:
- Candle version to all cake variants
- Items to 1.17 specific tags

Version 1.7.1.0
---------------
Added:
- Tomato Plants and Tomatoes
- Rice Plants and Rice
- Rain Detector
- Chocolate
- Chocolate, Berry and Carrot Cake
- Apple, Berry and Monster Pie
- Soups, Meat, Potato and Fish
- Melon Popsicle
- Fish entities: Perch, Pike, Tuna and Eel
- Particle effect for Infernal Rock
Removed:
- Gravel Variants
- Painting Templates
- Pumpkin Slices
- Grave and Nether Well generation
- Unused json and texture files
Modified:
- Particle effect for Hydro Rock
- Bone Sand and Wither Bone sand now produce Soul Fire
- Polished Netherrack now burn forever
- Slime Balls can now be placed on Pistons turning them to Sticky Pistons
- Custom paintings placed now use vanilla entities instead of custom ones
- Moved all registry items to the Deferred registry
Retextured:
- Mossy Cobblestone Bricks
- Polished Netherrack and Netherrack Pillar
- Rose
- Cooked Egg
- Drowned Flesh
- Canvas
Fixed:
- Hydro Rock Walls not connecting
- Filling one Glass Bottle on a Hydro Rock removes the bottle from the inventory
- Ladders not being climbable
- Wrong recipe for Stained Soul Glass Panes
- Crafting Guide bugs
- Several blocks not being in the appropriate tags

Version 1.7.0.4
---------------
Fixed:
- Wrong food saturation levels

Version 1.7.0.3
---------------
Fixed:
- Game crashing when trying to place paintings on horizontal faces

Version 1.7.0.2
---------------
Update mod to version 1.16.5

Version 1.7.0.1
---------------
Added:
- Config setting for structure separation
Modified:
- Tweaked Nether Well spawning rate
Fixed:
- Missing recipes for Peridotite, Pupur Block and Red Nether Bricks

Version 1.7.0.0
---------------
Updated logo
Added:
- Peridotite
- Polished Peridotite
- Peridotite Pillar
- Red Nether Pillar
- Cracked Red Nether Bricks
- Chiseled Red Nether Bricks
- Chiseled Purpur Block
- Hydro Rock
- Infernal Rock
- Bone Sand
- Wither Bone Sand
- Wither Bone Meal
- Peridotite world generation
- Fine Gravel world generation
- Hyrdo Rock world generation
- Infernal Rock world generation
- Rose world generation
- Nether Wells world generation
- Grave world generation
- Configuration file
Removed:
- Rose crafting recipe
- Fine Gravel recipe
- Unnecessary "air" recipes
Modified:
- Soul Glass can now be crafted with Soul Soil
- Right clicking Roses with Wither Bone Meal has a chance of turning it to a Wither Rose
- Wither Bone Meal can now be used as a fertilizer for Nether Warts
- Gunpowder Blocks can now be ignited using a Dispenser with a Flint and Steel
- Changed Black Dye crafting recipe from Wither Bones to Wither Bone Meal
- Global loot modifiers are now used instead of overwriting vanilla ones
Fixed:
- Pine Cones not dropping from spruce leaves
- Wrong tool type for some blocks
- Items not being added to the list of compostable items
- Duplicate Obsidian Pillar recipe

Version 1.6.7.3
---------------
Added:
- Canvas and Blank Paintings
- Crafting recipes for all paintings
- Tags for several items and block
Modified:
- Magma Bricks now burn forever
- Appropriate blocks are now immune to the Ender Dragon
- Furnaces and stone tools can now be crafted with Cobble Stone Bricks and Gravel Stone
- More of the crafting recipes are mod friendly and uses forge tags
Fixed:
- Painting items not being placed down properly

Version 1.6.7.2
---------------
Updated mod to version 1.16.4

Version 1.6.7.1
---------------
Updated mod to version 1.16.3

Version 1.6.7.0
---------------
Updated mod to version 1.16.2

Version 1.6.6.2
---------------
Fixed:
- Painting items crashing servers
- Json files generates unnecessarily

Version 1.6.6.1
---------------
Added:
- Bedrock Slab, Stairs and Wall
- Quartz Brick Slab, Stairs and Wall
- Cracked and Chiseled Nether Brick Slab, Stairs and Wall
- Cracked and Chiseled Blackstone Slab, Stairs and Wall
- Crimson and Warped Bookshelves
- Crimson and Warped Ladders
- Hyphae Crimson and Warped Slabs and Stairs
- Slabs and Stairs for all Stripped Wood versions
- Fences and Fence Gates for all Wood and Stripped Wood versions
Modified:
- Creative Tab sorting

Version 1.6.6.0
---------------
Updated mod to version 1.16.1

Version 1.6.5.0
---------------
Updated mod to version 1.15.2
Fixed item names

Version 1.6.4.0
---------------
Updated mod to version 1.15.1
Added:
- Obsidian Pillar
- Chiseled Obsidian
- Painting Items
- Languange support for pt_BR (Portuguese Brazil)
Modified:
- Roses can be placed in Flower Pots
- Roses can be crafted into Suspicious Stew

Version 1.6.3.0
---------------
Added:
- Snow Bricks
- Walls for all Blocks with Stairs and Slabs
- Roses, Pine Cones and Pumpkin Slices functionality with Composter
- Recipes for Stone Cutter
- Recipes for Smoker
- Recipes for Blast Furnace
- Recipes for Camp Fire
- Recipes for crafting Wither Bone into Black Dye
Removed:
- Cut Sandstone Slabs and Cut Red Standstone Slabs
Fixed:
- Magma Slab Blocks Burning
- Smooth Stone Stairs not registering properly

Version 1.6.2.0
---------------
Updated mod to version 1.14.4
Added:
- Blue Dye Block
Removed:
- Sticky Pistons slimey side
- Stairs and Slabs for some Vanilla Blocks
Modified:
- Recipe for Magma Bricks

Version 1.6.1.0
---------------
Added:
- Bookshelf Variations
- Ladder Variations
- Gold Bars
- Red Nether Brick Fence and Fence Gates
- Prismarine Arrow
- Recipe for Orange Dye from smelting a Pumpkin
- Recipe for Stone Tools with normal Stone
- Functionality for removing Slime Balls from Sticky Pistons
- Bonemeal functionality to Blaze Powder on Nether Warts
Modified:
- Silverfish now drop Iron Nuggets
- Blaze Powder can now be used as a fuel in Furnaces
- Changed recipe for normal Oak Bookshelf
- Changed recipe for Nether Brick Fence
- Item and Block registry to allow better integration with other mods
Retextured:
- Sticky side texture for Sticky Pistons
Fixed:
- Wither Bone Block burn time
- Magma Brick Slabs having the wrong lightMapCoords

Version 1.6.0.0
---------------
Added:
- Stairs for all blocks
- Slabs for all blocks
- Slabs and Stairs for all vanilla blocks
- Dye Storage Block
- Rose
- Pine Cone
- Polar Bear Fur and Meat
- Pumpkin Slices
- Cooked Egg
- Drowned Flesh
Modified:
- Fuel Values for relevant items
- Changed vanilla recipes for Bone Blocks, Pumpkin Pies, Pumpkin Seeds and Stone Slabs
Fixed:
- Wither Bones not dropping from Wither Skeletons
- Storage Blocks having the wrong recipes

Version 1.5.0.0
---------------
Updated mod to version 1.13.2
Added:
- Cobblestone Bricks
- Mossy Cobblestone Bricks
- Magma Bricks
- Terracotta Bricks
- Stained Terracotta Bricks
- Obsidian Bricks
- Fine Gravel
- Gravel Stone
- Fine Gravel Stone
- Gravel Bricks
- Pillar variations of blocks
- Polished variations of blocks
- Storage variations of blocks
- Wither Bone
- Magma Brick
```
