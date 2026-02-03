## Custom Recipe Type

Altar Rites are the custom recipe type implemented by Descended Angel, used by the Altar block.

This is an template structure for an Altar Rite recipe Json:
```
{
  "type": "descendedangel:altar_rite",

  "display_type": "altar.descendedangel.x",
  "required_halo_tier": X,

  "core": {
    "item": ""
  },

  "ring": [
    { "item": "" },
    { "item": "" },
    { "item": "" },
    { "item": "" },
    { "empty": "true" },
    { "item": "" },
    { "item": "" },
    { "item": "" }
  ],

  "result": {
    "item": "",
    "count": X
  }
}
```

### Step by Step Breakdown
`"type" : "descendedangel:altar_rite"` --> This is what specifies that the recipe is an altar rite recipe.

`"display_type" : "altar.descendedangel.x"` --> This is what determines the catagory of the ritual (purely cosmetic). There are 3 catagories in DA, ascendance, consecration and imbuement. Place one of these in the place of the x for the recipe to be valid.

`"required_halo_tier" : X` --> This is what specifies the specific halo required to start the Rite. This is an integer that ranges from 0, meaning no halo, to 9, meaning the highest Seraphim Halo.

`"core" : ""` -->  This is the item that is placed in the center of the Altar GUI. This can be any item from any mod.

`"ring" : []` --> This is the ring of items around the Core in the Altar GUI, which is where the materials for the Rite are placed. The stacks are limited to one item per slot. The order of the slots is clockwise, with the first slot being the topmost slot of the ring. Top, top-right, right, bottom-right, bottom, bottom-left, left, top-left. To specify if a slot is empty, use `"empty" : "true"` in the place of `"item" : ""`, as shown in the example.

`"result" : {"item" : "", "count" : X}` --> This is the section of the Json that specifies the result of the Rite, and the count is how many items are returned. These are placed in the core slot of the Altar GUI after the Rite is completed.

## KubeJS Support

Example KubeJS scripts for `descendedangel:altar_rite` recipes
are provided in:

```kubejs_templates/server_scripts/```

Copy these into your instance’s `kubejs/server_scripts/` folder as `descendedangel`. There is also a helper provided, to simplify writing the ring part of the altar rite. Another not is that display_type does not need to be specified, as there is a default that will appear if not manually added.