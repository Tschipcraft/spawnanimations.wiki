This data pack offers a tag list for included entities.

#### Exclude or include a specific mob type

To exclude or include a specific mob type, for example all zombies, you will have to edit the data pack.

1. Unzip the data pack
2. Navigate to /data/spawnanimations/tags/entity_types/dig_up_animation.json and remove or add any mob types that should be excluded/included
3. Rezip the data pack if needed

<details>
<summary>The dig_up_animation.json file should look something like this: (Click to expand)</summary>

```json
{
  "//comment": "Entities specified here will dig themselves up when a player is near or other exclusion criterias are met. You can add your own entities here",
  "replace": false,
  "values": [
    "minecraft:zombie",
    "minecraft:husk",
    "minecraft:drowned",
    "minecraft:skeleton",
    "minecraft:stray",
    "minecraft:spider",
    "minecraft:cave_spider",
    "minecraft:creeper",
    "minecraft:wither_skeleton",
    "minecraft:hoglin",
    "minecraft:zombified_piglin",
    "minecraft:strider",
    "minecraft:enderman",
    "minecraft:giant",
    "minecraft:magma_cube",
    "minecraft:slime"
  ]
}
```

</details>

The same also works for the always_poof_animation.json file

#### For Developers

To summon a mob that won't be affected by Spawn Animations, you can give it the tag exclude.

`/summon zombie ~ ~ ~ {Tags:[exclude]}` or `tag @s add exclude`
