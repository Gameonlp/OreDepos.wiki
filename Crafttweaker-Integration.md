There are currently two custom functions to add recipes for the Chemical Plant, the first function has an output slot for an item the second does not.

The corresponding import is:

``import mods.oredepos.ChemicalPlant;``

//addRecipe(String name, IItemStack[] inputs, IFluidStack[] fluidInputs, IItemStack outItem, IFluidStack outFluid, int energy, int ticks)

``ChemicalPlant.addRecipe("testrecipepleaseignore",
    [<item:minecraft:polished_diorite>],
    [<fluid:minecraft:water> * 1000],
    <item:minecraft:polished_diorite>,
    <fluid:minecraft:water> * 1000,
    0,
    0
);``


//addRecipe(String name, IItemStack[] inputs, IFluidStack[] fluidInputs, IFluidStack outFluid, int energy, int ticks)

``ChemicalPlant.addRecipe("testrecipepleaseignore",
    [<item:minecraft:polished_diorite>],
    [<fluid:minecraft:water> * 1000],
    <fluid:minecraft:water> * 1000,
    0,
    0
);``