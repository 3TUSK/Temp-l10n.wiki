Here I will collect all kinds of available ZenScript method(s) which aren't recorded into neither [MineTweaker Wiki](http://minetweaker3.powerofbytes.com/wiki/Main_Page) nor [ModTweaker Syntax](http://www.blamejared.com/modtweaker/), just for convenience.

Current Status: WIP. Welcome to provide more suggestions.
(TerraFirmaCraft? I gave up. I *am* waiting TFC2.)

--------

#####Part 1 [WaterPower by huanghongxun](https://github.com/huanghongxun/WaterPower/)  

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

#####Part 2 [RotaryCraft by Reika](https://github.com/ReikaKalseki/RotaryCraft)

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

#####Part 3 [Foodcraft by Darost from InfinityStudio](https://github.com/InfinityStudio/FoodCraft)
WIP. Coming soon.

--------

#####Part 4 [Storage Drawers by jaquadro](https://github.com/jaquadro/StorageDrawers/)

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

#####Part 5 [TechReborn by TeamTechReborn](https://github.com/TechReborn/TechReborn/)

````
//Unfinished. Untested, users own their risk.
import mods.techreborn.alloySmelter;
import mods.techreborn.assemblingMachine;
import mods.techreborn.blastFurnace;
import mods.techreborn.centrifuge;
import mods.techreborn.chemicalReactorRecipe;
import mods.techreborn.grinder;
import mods.techreborn.inplosionCompressor;
import mods.techreborn.industrialElectrolyzer;
import mods.techrebron.industrialSawmill;
import mods.techreborn.lathe;
import mods.techreborn.plateCuttingMachine;

//Any parameter end with *Stack* means it doesn't support oredict.
//tickTime, euPerTick are both integers.

alloySmelter.addRecipe(outputStack, input1, input2, tickTime, euPerTick);
alloySmelter.removeRecipe(outputStack);

assemblingMachine.addRecipe(outputStack, input1, input2, tickTime, euPerTick);
assemblingMachine.removeRecipe(outputStack);

//needHeat--->boolean
blastFurnace.addRecipe(outputStack1, outputStack2, input1, input2, tickTime, euPerTick, needHeat);
blastFurnace.removeRecipe(outputStack);

centrifuge.addRecipe(outputStack1, outputStack2, outputStack3, outputStack4, input1, input2, tickTime, euPerTick);
centrifuge.removeRecipe(outputStack);

chemicalReactorRecipe.addRecipe(outputStack1, input1, input2, tickTime, euPerTick);
chemicalReactorRecipe.removeRecipe(outputStack);

grinder.addRecipe(outputStack1, outputStack2, outputStack3, outputStack4, input1, input2, tickTime, euPerTick);
grinder.removeRecipe(outputStack);

implosionCompressor.addRecipe(outputStack1, outputStack2, input1, input2, tickTime, euPerTick);
implosionCompressor.removeRecipe(outputStack);

//inputCell should only for the empty cell
industrialElectrolyzer.addRecipe(outputStack1, outputStack2, outputStack3, outputStack4, inputCell, input2, tickTime, euPerTick);
industrialElectrolyzer.removeRecipe(outputStack);

//useOredict--->boolean;
industrialSawmill.addRecipe(outputStack1, outputStack2, outputStack3, input1, input2, fluidStack, tickTime, euPerTick);
industrialSawmill.addRecipe(outputStack1, outputStack2, outputStack3, input1, input2, tickTime, euPerTick);
industrialSawmill.addRecipe(outputStack1, outputStack2, outputStack3, input1, input2, tickTime, euPerTick, useOredict);
industrialSawmill.addRecipe(outputStack1, outputStack2, outputStack3, input1, input2, fluidStack, tickTime, euPerTick, useOredict);
industrialSawmill.removeRecipe(outputStack);

lathe.addRecipe(outputStack, input1, ticktime, euPerTick);
lathe.removeRecipe(outputStack);

plateCuttingMachine.addRecipe(outputStack, input1, ticktime, euPerTick);
plateCuttingMachine.removeRecipe(outputStack);

````

--------

#####Part 6 [AcademyCraft by LambdaInnovation](https://github.com/LambdaInnovation/AcademyCraft/)

````
import mods.academycraft.ImagFusor;
import mods.academycraft.MetalFormer;

//liquidAmount is an integer.
ImagFusor.addRecipe(outputStack, inputStack, liquidAmount);

MetalFromer.addEtchRecipe(outputStack, inputStack);
MetalFormer.addInciseRecipe(outputStack, inputStack);
MetalFormer.addPlateRecipe(outputStack, inputStack);
````