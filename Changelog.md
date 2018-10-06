### **Beta 0.8**

Backpacks no longer use the chestplate slot. Now to equip or unequip them you must use the new buttons in the GUI. 

Added the Campfire block. It is a spawn point marker. Works in tandem with sleeping bags (but not regular beds). To use, simply place near (8 blocks) from your backpack, sleep in the sleeping bag. Wake up, take your backpack, leave and die. You will respawn at the campfire.

Completely integrated the CopterPack. Only available when Buildcraft is installed. It can use Buildcraft, Forestry and MFR fuels:

- Sneak + N (Or the hose switch button) to turn on/off. N to switch between Hover and normal modes.

Added the Steam Jetpack. Only available when Railcraft is installed. You can load water with buckets or by standing in water pools. Add coal. Be careful.

-  Sneak + N (Or the hose switch button) to turn on/off.

Added the clockwork crossbow (creative only, WIP). Uses arrows.

Added a GUI overlay for all wearables to show Tank Information. 

Added an optional status effects GUI overlay. Enabled by default.

Added inflatable boats. They don't break on impact. Just that and look pretty for the moment.

Increased the Machete's damage value to reflect its cost. Also increased slightly its usefulness with wood. 

Slightly increased the Piston Boots' armor value.

Removed the Adventurer's suit. It will come back as a different armor set.

The hose can now "milk" mooshrooms too and fill your backpack with mushroom stew, like it does with cows and milk.

Added abilities to the following backpacks:

- Iron Golem: Makes you inmune to fall damage while worn.

- Sunflower: If you are under the sun, will slowly feed you.

- Mooshroom: Makes mushroom soup in the same way the cow produces milk.

- Spider: When wearing this backpack you'll be able to tame spiders and ride them. Simply right click a spider for this to happen.

- Horse: Horses or donkeys you tamed and assigned a name with a Name Tag will follow you when you are wearing this backpack.

- Rainbow backpack's ability will now stop the sound AND the buff if you remove it.

Added more config options.

Added more localization strings.

Fixed several bugs:

- Issues #37, #40, #36, #34, possibly #32, #31 and many more not reported at GitHub, including the on death placement, the weird dissapearances, the enchantment problems, the NBT erasing, the Bat backpack weird night vision problem, and some synchronization bugs with different clients. Hose issues have been resolved as well.

Probably created more exciting, exotic, fun bugs.

Removed Herobrine Backpack.
### **Beta 0.7.5**

Added CopterPack (Experimental, and only available when using Buildcraft):  

* Rightclick it, load with either fuel or oil from Buildcraft, put it on your chest armor slot.
* Shift+[Open Backpack Inventory] Key (Default 'B') to turn the CopterPack on/off 
* [Open Backpack Inventory] Key (Default 'B') to switch between normal operation and hover mode once it's turned on.
* Open to discussion/improvement.

Fixes Issue #31 - Server crash when crafting hose.

Fixes some other minor bugs.

Creates other bugs.

Electric Backpack has a new skin.


### **Beta 0.7.4**

Fixes server crash about "RenderPlayer" silliness.  
New Ability for the Slime backpack: besides the current noise when sprinting, the Slime backpack now makes you all slippery. Also when at night in a Full Moon you'll move faster.  
Fixed recipe colored wool usage.  
Fixed crash when using Bibliocraft armor stands (might fix other things too).


### **BETA 0.7.3**
Fixed the hose dupe bug from 0.7.2. 
Made the Rainbow backpack 85% less annoying.  
Fixed a couple recipe derps.  
Started integration with Baubles. You can now wear the backpack in the amulet slot. Abilities will work, but the GUI wont.  


### **BETA 0.7.2 THE MERRY CHRISTMAS UPDATE**

Closed Issue #19 - Fixed the bucket exchange in the Gui.  
Closed Issue #10 - Backpacks will place on death up to 12 blocks away and 7 blocks below or above the point where you die.  
Fixed a big number of other bugs.  
Added a Christmas surprise. And other surprises in the future part of the surprising secret surprise feature. Surprise.  
The network code has been rewritten from the ground up so backpacks should behave better in servers.  
Should Fix:  
Issue #21 - Syncrhonization of tool cycling, death placement, hose switching has been rewritten. Testing in servers is required.  
Issue #18 - The particles should be visible for all the clients.  
All recipes (for the craftable backpacks) now show in NEI. Should show in other mods that show recipes.  
All relevant recipes now use the Ore Dictionary.  
Added sound to the backpack placement.  
New GUI:  
* Crafting GUI deprecated, a crafting matrix is now located in the regular GUI.  
* Smart GUI: shift clicking will attempt to place the items in their respective slots.
* Updates whenever the inventory changes, no more derping when grabbing stuff from NEI or the floor.
* MOAR SLOTS : 39 slots for items.
* No more Backpack-ception: Backpacks can't go inside other backpacks or inside themselves. 
New backpack model. New textures for all backpacks. 
Added 9 new backpacks:  
* Overworld, Villager, Iron Golem, Squid, Silverfish, Horse, Carrot, Bat and Sunflower 

Villager backpacks can be bought from Priest and Librarian villagers.

Iron Golem backpacks can be found in some village chests.  
Added config option to add Pigman backpacks to desert temple chests.  
Added config option to add a Standard Backpack to the bonus chest.  
Fixed a bunch of localization strings.  
Added Italian Localization, courtesy of FreddyHair.  
Added Extended compatibility for Tinker's Construct and Thermal Expansion. Added more tools to the tool slots: Flint&Steel, Shears, FishingRod.  
Fixed the cow again, for the millionth time.  

### **0.7-beta:**
Increased backpack item slots to 16.  
Changed the GUIs a bit.  
The creeper backpack now only activates when near another player, the cooldown is every 2 minutes.  
The bookshelf backpack now works properly when placed 2 blocks away from an enchanting table. If you see the particles, then it's right.  
Fixed a number of bugs: The cow backpack not eating the wheat properly, sync problem with filling tanks with the hose, milk not clearing potion effects when drank from the hose, tool slots not accepting the TConstruct mattock and other tools.  
Added russian localization, courtesy of NightKosh.  
A few under-the-hood optimizations here and there.  
The chicken and pig backpacks now activate for the first time after only 5 seconds. Should help youtubers show them off in a friendlier way.  
Cow backpack now fills left tank first and then right tank.  