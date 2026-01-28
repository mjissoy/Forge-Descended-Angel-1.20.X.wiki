## Custom Consumable Items

Descended Angel adds a type of item called the Sacred Writing, which is a consumable item that can be crafted using an Altar Rite. All Sacred Writings are implemented by using a core type category stored in an `nbt`, and then having specific recipes that have these sacred writings as the result, with the `nbt` attatched. There are currently three types of Sacred Writings implemented into the Mob, being **weather**, **spawn_entity**, and **spawn_structure**. Using these types, the Descended Angel has currently 6 basic sacred writings, being Rainfall, Clear Skies, Summon Ruined Portal, Spawn Villagers, and Spawn Village Inhabitants.

There are two parts to a sacred writing Json, the top half, where the type and effects of the type are specified, and then a _common_ display section where a name and flare text (multiple lines are allowed) for each sacred writing is written, which will be appended to the tooltip of the basic Sacred Writing Item.

### Spawn Entity
This Sacred Writing type allows a sacred writing to summon entities upon use. An example is the `spawn_villages` sacred writing;
```
{
  "type": "descendedangel:spawn_entity",
  "entities": [
    {"id" : "minecraft:villager", "weight" : 0.7 },
    {"id" : "minecraft:iron_golem", "weight" : 0.1 },
    "minecraft:wandering_trader"
  ],
  "count": 10,
  "radius": 4.0,

  "display": {
    "name": "Scripture of Mass Summoning",
    "tooltip": [
      "Summons the inhabitants of a Village, from another world."
    ]
  }
}
```
`"entities" : []` --> both entity and entities works for this section. With `"entity" : ""`, a single mob can be specified, and with `"entities"`, a group of mobs can be specified. For each mob, there are two ways to name them. Using `{"id" : "", "weight" : X}`, where the `"id"` is the mob itself, and the `"weight"` specifies how much of the total count is that mob, in % from 0 to 1. If a weight is missing, the mob is given the remaining weight out of 1. If no weights are specified, then the percentage is split by 1/number of ids. The second way is to just specify the mob id, like with the `"entity"` method. 

`"count" : X` --> This determines how many mobs appear after using the Sacred Writing. This can be any number in a range specified in the Configs.

`"radius" : X.X` --> This is a float that determines how far from the player the mobs will spawn. They will appear randomly across the radius.

### Spawn Structure

This Sacred Writing type allows a sacred writing to spawn a structure upon use. An example is the spawn_ruined_portal sacred writing.
```
{
  "type": "descendedangel:spawn_structure",
  "mode": "command",
  "structure": "minecraft:ruined_portal",
  "offset": [0, 0, 24],

  "display": {
    "name": "Scripture of Descent",
    "tooltip": [
      "Calls forth a doorway to the land surrounding Hell."
    ]
  }
}
```
`"structure" : ""` -->
The structure to spawn. This must be a valid structure ID registered in the game (vanilla or modded).

`"mode" : ""` -->
Determines how the structure is placed.
* `"command"`: Places the structure using Minecraft’s internal command-style placement logic (similar to /place structure). This mode ignores rotation and mirroring options.
* `"template"`: Places the structure using the structure template system. This mode supports rotation, mirroring, and optional entity inclusion. (default)

`"offset" : [x, y, z]` -->
An integer array that offsets the structure’s spawn position relative to the player.
`x → East/West offset`
`y → Vertical offset`
`z → North/South offset`
This is commonly used to prevent structures from spawning directly on top of the player.


### Adding New Sacred Writings
Modpack creators and server owners can add Sacred Writings using a datapack or custom mod. Sacred Writing JSON files can be placed in any valid datapack location, for example: `<instance>/datapacks/<packname>/data/<namespace>/sacred_writs/`. This also works for mods, as they can be placed in: `src/main/resources/data/<your_modid>/sacred_writs/`.

Once added, the writings will be loaded automatically when the world starts or when /reload is run.

## KubeJS Support
Definition Location

Sacred Writs are datapack JSON files loaded from: `data/<namespace>/sacred_writs/<id>.json`

With KubeJS: `kubejs/server_scripts/descendedangel`

#### Helpers
There is a template for the sacred writing and the altar rite in `kubejs_templates/server_scripts/sacred_writ_example_and_recipe.js`

Add a new sacred writing
```
addSacredWrit("kubejs:holy_rain", {
  type: "descendedangel:weather",
  weather: "rain",
  duration: 24000,
  display: { name: "Scripture of Rain", tooltip: ["Calls forth holy rain."] }
})
```


Add a sacred writing to an altar rite
```
result: sacredWrit("kubejs:holy_rain", 1)
```
