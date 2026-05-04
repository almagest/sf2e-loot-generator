# SF2E Loot Generator

A Foundry VTT v14 module for Starfinder 2E that creates loot actors and adds randomized SF2E compendium items to new or existing actors.

## Features

- Adds a **Generate Loot** button to the Actors directory for GMs.
- Adds an **Add Loot** header button to actor sheets.
- Creates SF2E `loot` actors with randomized inventory.
- Adds randomized physical items to existing actors.
- Filters by item type, rarity, level range, traits, and label/name text.
- Can generate by manual rarity counts or by the encounter treasure budget table inherited from the PF2E version.
- Can fill unspent encounter budget with SF2E coinage.
- Stores the last generator settings on the target actor.

## Installation

Install from Foundry's **Install Module** dialog with this manifest URL:

```text
https://github.com/almagest/sf2e-loot-generator/releases/latest/download/module.json
```

## Local Development

Copy or symlink this folder into your Foundry user data modules directory as `sf2e-loot-generator`, then enable **SF2E Loot Generator** in the world module settings.

Example:

```bash
ln -s /home/almagest/foundry/sf2e-loot-generator ~/.local/share/FoundryVTT/Data/modules/sf2e-loot-generator
```

Adjust the destination if your Foundry user data path is different.

## Compatibility

- Foundry VTT `14.360`, maximum major version `14`.
- SF2E system `1.0.3`, maximum major version `1`.
