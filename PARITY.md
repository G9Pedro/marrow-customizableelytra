# Parity with Customizable Elytra

Upstream: `Hidoni/CustomizableElytra` at `02e5114e673ba86a881c1059d955011cde411533`.

## Features

| Feature | Here |
|---|---|
| Wing item with 432 durability and its own creative tab | same |
| Split an elytra into wings and combine two wings, wear averaged | same |
| Dye each wing, mixed as Minecraft mixes leather | same |
| Banner on each wing, replacing its dye; no dye or second banner after | same |
| Glowing wing (glow ink sac), hidden cape (paper) | same |
| Armour trim on each wing | same, through this mod's own smithing recipe |
| Washing at a water cauldron | same |
| Worn and inventory look per wing | armour layers and a layered item model |

## Differences

| Upstream | Here | Why |
|---|---|---|
| Trim on a worn wing uses Minecraft's colour palette | Both wings with the same trim: same. Different trims: the pattern in one flat colour per material | worn layers take a texture and a tint, no palette |
| `minecraft:elytra` is added to the trimmable armour tag | The mod's smithing recipe takes the eighteen templates and the vanilla materials | trims have to be kept per wing |
| Any number of banner patterns | The first six per wing are drawn | at most 16 worn layers |
| Banner patterns of other mods (Ice and Fire, MCA) | not drawn | those mods are not on Marrow |
| Broken wings show their own colours and trim | Minecraft's broken elytra picture | |
| Hidden cape and glow apply to the cape too when a cape mod draws it | only the elytra | |
| When only the right wing is enchanted, combining and splitting enchants both wings | Only the left wing has the enchantments afterwards | upstream copies them |
| Changing an elytra or wing keeps a lore it already had | The lore is replaced by this mod's lines | the lines about each wing are lore |
