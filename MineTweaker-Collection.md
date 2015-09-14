Here I will collect all kinds of available ZenScript method(s) which aren't recorded into neither [MineTweaker Wiki](http://minetweaker3.powerofbytes.com/wiki/Main_Page) nor [ModTweaker Syntax](http://www.blamejared.com/modtweaker/), just for convenience.

Current Status: WIP. Welcome to provide more suggestions.
(TerraFirmaCraft? I gave up. I *am* waiting TFC2.)

--------

Part 1 [WaterPower by huanghongxun](https://github.com/huanghongxun/WaterPower/)
````
//All input and output are IItemStack, which means oredict entry is invalid.
//All input and output cannot be null.
import mods.waterpower.Machines;

Machines.addCrusherRecipe(input, output);
Machines.addLatheRecipe(input, output);
Machines.addCutterRecipe(input, output);
Machines.addCompressorRecipe(input, output);
Machines.addCentrifugeRecipe(input, output);
Machines.addAdvancedCompressorRecipe(input, output);
Machines.addSawmillRecipe(input, output);

Machines.removeCrusherRecipe(input, output);
Machines.removeLatheRecipe(input, output);
Machines.removeCutterRecipe(input, output);
Machines.removeCompressorRecipe(input, output);
Machines.removeCentrifugeRecipe(input, output);
Machines.removeAdvancedCompressorRecipe(input, output);
Machines.removeSawmillRecipe(input, output);
````
--------

Part 2 [RotaryCraft by Reika](https://github.com/ReikaKalseki/RotaryCraft)
````
import mods.rotarycraft.Grinder;
import mods.rotarycraft.PluseJet;
import mods.rotarycraft.Friction;

//Here, both input and output are IIngredient, which means that oredict entry is available.
//factor is a double which represents the amount of lubricant.
//**More information demanded**
Grinder.addRecipe(input, output);
Grinder.addSeed(input, factor);

//Similar as grinder above.
PluseJet.addRecipe(input, output);

//Similar as grinder above. Both temperature and time are *integer*.
Frication.addRecipe(input, output, temperature, time);
````

--------

Part 3 [Foodcraft by Darost from InfinityStudio](https://github.com/InfinityStudio/FoodCraft)
WIP. Coming soon.

--------

Part 4 [Storage Drawers by jaquadro](https://github.com/jaquadro/StorageDrawers/)
````
import mods.storagedrawers.Compaction;
import mods.storagedrawers.OreDictionaryWhitelist;
import mods.storagedrawers.OreDictionaryBlacklist;

//Note: integer must be 4 or 9;otherwise you'll get error.
Compaction.add(upperLevelStack, lowerLevelStack, integer);

//For oredict convert
OreDictionaryWhitelist.add(name);
OreDictionaryBlacklist.add(name);
//Note that this one is for prefix
//E.g. add "ore" will disable the conversion among all types of equivalent ores.
OreDictionaryBlacklist.addPrefix(prefix);
````

--------

Part 5 [TechReborn by TeamTechReborn](https://github.com/TechReborn/TechReborn/)

````
//Unfinished. Untested, users own their risk.
import mods.techreborn.alloySmelter;
import mods.techreborn.assemblingMachine;
import mods.techreborn.blastFurnace;
import mods.techreborn.centrifuge;
import mods.techreborn.chemicalReactor;
import mods.techreborn.grinder;
import mods.techreborn.inplosionCompressor;
import mods.techreborn.industrialElectrolyzer;
import mods.techrebron.industrialSawmill;
import mods.techreborn.lathe;
import mods.techreborn.plateCuttingMachine;

//Leave here and waiting for finish.
````

--------