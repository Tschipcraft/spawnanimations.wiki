This project supports adding or removing the currently existing animations to any entity in the game.

Since Mojang decided to rename the registries for Minecraft 1.21, there are two locations:

| Minecraft 1.17x-1.20.6                         | Minecraft 1.21+                               |
| ---------------------------------------------- | --------------------------------------------- |
| _/data/spawnanimations/tags/**entity_types**/_ | _/data/spawnanimations/tags/**entity_type**/_ |


## Data Pack version

1. Unzip the data pack and navigate to the directory.  
   Here you will find the files `dig_up_animation.json`, `always_poof_animation.json`, `can_wear_armor.json`, `exclude.json` and the particles subfolder.

2. To add the dig up animation to an entity, simply append the entity ID to the `dig_up_animation.json` file. To use the poof animation instead, append it to **both** `dig_up_animation.json` and `always_poof_animation.json` (Will be changed in the future).  
   To give it nether or end particles, also append it to the `end_mob.json` and/or `nether_mob.json` files in the particles subfolder.  
   If the entity supports wearing armor, add it to the `can_wear_armor.json` file.  
   The `exclude.json` file is primarily used for technical entities. To exclude an entity, simply remove it from the other files instead of adding it here.  
   Make sure that the files are [properly formatted according to the JSON specifications](https://jsonformatter.curiousconcept.com/?template=twospace).

3. Re-zip the data pack if needed.

[Take a look at the files here on GitHub](https://github.com/Tschipcraft/spawnanimations/tree/master/data/spawnanimations/tags/entity_type).

## Mod version

1. Unzip the mod using tools like [7-zip](https://github.com/ip7z/7zip) (or forks of it like [NanaZip](https://github.com/M2Team/NanaZip)) and navigate to the directory.  
   Here you will find the files `dig_up_animation.json`, `always_poof_animation.json`, `can_wear_armor.json`, `exclude.json` and the particles subfolder.

2. To add the dig up animation to an entity, simply append the entity ID to the `dig_up_animation.json` file. To use the poof animation instead, append it to **both** `dig_up_animation.json` and `always_poof_animation.json` (Will be changed in the future).  
   To give it nether or end particles, also append it to the `end_mob.json` and/or `nether_mob.json` files in the particles subfolder.  
   If the entity supports wearing armor, add it to the `can_wear_armor.json` file.  
   The `exclude.json` file is primarily used for technical entities. To exclude an entity, simply remove it from the other files instead of adding it here.  
   Make sure that the files are [properly formatted according to the JSON specifications](https://jsonformatter.curiousconcept.com/?template=twospace).

3. Re-zip the mod and change the file extension back to <kbd>.jar</kbd>.

[Take a look at the files here on GitHub](https://github.com/Tschipcraft/spawnanimations/tree/master/data/spawnanimations/tags/entity_type).

> [!Tip]
> If you want to add a failsafe (e.g. when adding modded or version dependent entities), wrap the entries inside a `{"id": "<id>", "required": false}` block.

As an alternative to installing third-party tools for unpacking the mod version, you can also [[build the project from source|Building-from-Source]].


## For Developers

To summon a mob that won't be affected by Spawn Animations, you can give it the tag `ts.sa.exclude`.

`/summon zombie ~ ~ ~ {Tags:[ts.sa.exclude]}` or `tag @s add ts.sa.exclude`

<sub>For v1.10.3 and below, this tag was simply `exclude`.</sub>

***

If you have any questions, need help or want to suggest changes, feel free to [open an issue here on GitHub](https://github.com/Tschipcraft/spawnanimations/issues).
