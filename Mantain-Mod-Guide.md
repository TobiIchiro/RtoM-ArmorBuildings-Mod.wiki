> [!IMPORTANT]
> This guide will asume you know how to unpack and pack files using `retoc`, and edit/save files with `UAssetGUI` and `VSCode`

# Custom Armor Recipes Mod
Follow this guide if you want to update Custom Armor Recipes Mod if no longer updates after TU
## Download Required Files
Please Download from `modified-json/ArmorSets`
* `RohanPack_RohanSet.json`
* `EntPack_EntSet.json`
* `OrcHunterPack_OrcHunterSet.json`
* `LordOfMoria_LorOfMoriaSet.json`
* `OriginSet.json`
* All future `JSON` From each future DLC
* `NameMap.json`
* `autoWhiteBlackBold.py`

## Modifying DT_ItemRecipes.json
1. Open your DT_ItemRecipes.json
2. In `NameMap` section, scroll down to the end and paste the content inside `NameMap.json`
3. Go to last entry of `Exports.Table.Data` and after it paste every Armor `JSON`.
4. Run `autoWhiteBlackBold.py` to restore Shayar, Amzul and Masharuz Recipes

## Repacking
1. Save as `DT_ItemRecipes.uasset` in your mod directory, following the same path<br/>
    `MyMod_P/Moria/Content/Tech/Data/Items/`
2. Repack with `retoc`

# More Buildings Mod
Follow this guide if you want to update More Buildings Mod if no longer updates after TU
## Download Required Files
Please Download from `modified-json/Buildings`
* `NewArchitectureStrings.json`
* `NewConstructions.json`
* `NewConstructionsRecipes.json`
* `RestoredBuildings.json`

## Modifying Files
### Acrhitecture String Table
1. Copy everything from `NewArchitectureStrings.json` and pase it in `Architecture.json`
2. Save as `Architecture.uasset` in your mod directory, following the same path<br/>
    `MyMod_P/Moria/Content/Tech/Data/StringTables/`
### DT_Constructions.json
1. Copy everyting from `NewConstructions.json` NameMap and paste it in `DT_Constructions.json` NameMap Section
2. Copy everything from `NewConstructions.json` Data and paste it in `DT_Constructions.json` Exports.Table section after last entry
3. Save as `DT_Constructions.uasset` in your mod directory, following the same path<br/>
    `MyMod_P/Moria/Content/Tech/Data/Building/`
### DT_ConstructionRecipes.json
1. Copy everyting from `NewConstructionsRecipes.json` NameMap and paste it in `DT_ConstructionRecipes.json` NameMap Section
2. Copy everything from `NewConstructionsRecipes.json` Data and paste it in `DT_ConstructionRecipes.json` Exports.Table section after last entry
3. Look for every construction name in `RestoredBuildings.json` and change in `Defaultunlocks` -> `UnlockType` -> `EMorRecipeUnlockType::Manual` to `EMorRecipeUnlockType::DiscoverDependencies`
4. Save as `DT_ConstructionRecipes.uasset` in your mod directory, following the same path<br/>
    `MyMod_P/Moria/Content/Tech/Data/Building/`