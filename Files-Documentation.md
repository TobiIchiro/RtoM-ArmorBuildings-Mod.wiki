# Needed Software
* [Retoc](https://github.com/trumank/retoc/releases/latest)
* [UAssetGUI](https://github.com/atenfyr/UAssetGUI/releases/latest)
* [FModel](https://fmodel.app/)
* [Visual Studio Code](https://code.visualstudio.com/)
# Unpacking
1. Download Retoc and extract `.zip` file on working directory i.e `WorkingDirectory/Retoc`
2. Open a terminal where Retoc.exe is located
3. Type this command in terminal:<br\>
`.\retoc.exe to-legacy --version UE4_27 [path to Moria-WindowsNoEditor] [path to unpack]`<br/>
Example:<br/>
`.\retoc.exe to-legacy --version UE4_27 E:\Juegos\Epic\ReturnToMoria\Moria\Content\Paks F:\RtoM\retocExports`

# Add Custom Recipe
1. Download UAssetGUI and Visual Studio Code or other `JSON` Editor
2. Open UAssetGUI and look for `DT_ItemRecipes.uasset` and `DT_Armor.uasset`
    > [!TIP]
    > You can find it in `UnpackedFolder/Moria/Content/Tech/Data/Items` Change `UnpackedFolder` to where you unpacked the game
3. Save the files as `DT_ItemRecipes.json` and `DT_Armor.json` inside other directory let's call it `jsonFiles`
4. Open your  `JSON` Editor, open `DT_ItemRecipes.json` and `DT_Armor.json`
## DT_Armor.json
1. Here you will look for the name of the armor you want to be craftable.
    > You can find it in `NameMap` section
2. Copy the name
## DT_ItemRecipes.json
1. Go to `NameMap`section and after look for `"Object"`, add a comma and paste like this:
    ```
    "Object",
    "Armor.[ArmorName]",
    "[ArmorName]"
    ```
    > It should like this:
    ```
    "Object",
    "Armor.EntPack_EntSet_HelmetArmor",
    "EntPack_EntSet_HelmetArmor"
    ```
2. Download the Recipe Template<br/>
    [Item Recipe Template](https://github.com/TobiIchiro/RtoM-Armor-Buildings-Mod/wiki/Item-Recipe-Template)
3. Modification of the Recipe Template
    * Paste Name:<br/>
        Paste your armor name in line 8 and line 34<br/>
        `"Name": "EntPack_EntSet_HelmetArmor"`<br/>
        ...<br/>
        `"Value": "Armor.EntPack_EntSet_HelmetArmor"`
    * Selecting your Crafting Station:<br/>
        On line 85 write your crefting sation<br/>
        `"Value": "CraftingStation_FloodedForge"`<br/>
        If you wanto to add more crafting stations, copy everything from line 65 to 88. Add a comma after `}` and paste what you've copied.
        For a list of crafting station visit: [Crafting Station List](https://github.com/TobiIchiro/RtoM-Armor-Buildings-Mod/wiki/Lists#crafting-stations-list)
    * Selecting your materials:<br/>
        Look for `DefaultRequiredMaterials`, then scroll down to find `MaterialHandle`, then `RowName`, in value type your desired material.<br/>
        Scroll down to find count and edit the amount of items.<br/>
        If you want to add more materials, copy from the template, lines 174-245
    * Required Materials
    * Required Constructions
4. Go to last entry of `Exports.Table.Data` and after it paste your Recipe
5. Save `DT_ItemRecipes.json`
6. Open `DT_ItemRecipes.json` using `UAssetGUI`
7. Save as DT_ItemRecipes`.uasset` in your mod directory, following the same path<br/>
    `MyMod_P/Moria/Content/Tech/Data/Items/`
# Repacking
1. Open a terminal where Retoc.exe is located
2. Type this command in terminal:<br\>
`\retoc.exe to-zen --version UE4_27 [path to MyMod_P] [path to save MyMod_P.utoc]`<br/>
Example:<br/>
`.\retoc.exe to-zen --version UE4_27 F:\RtoM\modsRepository\RtoMCustomArmors_P F:\RtoM\modsRepository\mod\RtoMCustomArmors_P`


> [!IMPORTANT]
> if the mod stops updating with each mayor update (TU) follow [Mantain Mod Guide](https://github.com/TobiIchiro/RtoM-Armor-Buildings-Mod/wiki/Mantain-Mod-Guide#custom-armor-recipes-mod)