# Miscellaneous Items

Pure Ores adds mineral-themed food items and crafting ingredients alongside its tools, weapons, armor, and blocks.

## Food and drinks

Pure Ores includes eight mineral apples and eight mineral carrots.

The mineral apples use Minecraft's vanilla Golden Apple food component. The mineral carrots use Minecraft's vanilla Golden Carrot food component.

This means the Pure Ores versions use the same food values and effects as their vanilla counterparts. Their appearance and crafting recipes distinguish them by mineral type.

## Mineral apples

All eight mineral apples:

- Use the Golden Apple food component
- Have the `Rare` item rarity
- Are associated with one of the eight Pure Ores materials

| Item | Registry name | Food component | Rarity |
|---|---|---|---|
| Moonstone Apple | `pureores:moonstone_apple` | Golden Apple | Rare |
| Fire Opal Apple | `pureores:fire_opal_apple` | Golden Apple | Rare |
| Jadeite Apple | `pureores:jadeite_apple` | Golden Apple | Rare |
| Ametrine Apple | `pureores:ametrine_apple` | Golden Apple | Rare |
| Chrysoberyl Apple | `pureores:chrysoberyl_apple` | Golden Apple | Rare |
| Sapphire Apple | `pureores:sapphire_apple` | Golden Apple | Rare |
| Black Diamond Apple | `pureores:black_diamond_apple` | Golden Apple | Rare |
| Lonsdaleite Apple | `pureores:lonsdaleite_apple` | Golden Apple | Rare |

### Mineral apple behavior

Because these items use Minecraft's Golden Apple food component, they provide the same food value and status effects as a vanilla Golden Apple.

The material name changes the item and its recipe, but does not create a separate food effect for each mineral.

## Mineral carrots

All eight mineral carrots use Minecraft's vanilla Golden Carrot food component.

| Item | Registry name | Food component | Rarity |
|---|---|---|---|
| Moonstone Carrot | `pureores:moonstone_carrot` | Golden Carrot | Common |
| Fire Opal Carrot | `pureores:fire_opal_carrot` | Golden Carrot | Common |
| Jadeite Carrot | `pureores:jadeite_carrot` | Golden Carrot | Common |
| Ametrine Carrot | `pureores:ametrine_carrot` | Golden Carrot | Common |
| Chrysoberyl Carrot | `pureores:chrysoberyl_carrot` | Golden Carrot | Common |
| Sapphire Carrot | `pureores:sapphire_carrot` | Golden Carrot | Common |
| Black Diamond Carrot | `pureores:black_diamond_carrot` | Golden Carrot | Common |
| Lonsdaleite Carrot | `pureores:lonsdaleite_carrot` | Golden Carrot | Common |

### Mineral carrot behavior

Because these items use Minecraft's Golden Carrot food component, they provide the same food value as a vanilla Golden Carrot.

They do not define additional custom status effects in `ModItems.java`.

## Ingredients

Pure Ores adds two types of mineral crafting ingredients:

1. Refined mineral items
2. Mineral dusts

These items are used in recipes for tools, weapons, armor, food, blocks, and other mineral-related content.

## Refined minerals

| Item | Registry name |
|---|---|
| Moonstone | `pureores:moonstone` |
| Fire Opal | `pureores:fire_opal` |
| Jadeite | `pureores:jadeite` |
| Ametrine | `pureores:ametrine` |
| Chrysoberyl | `pureores:chrysoberyl` |
| Sapphire | `pureores:sapphire` |
| Black Diamond | `pureores:black_diamond` |
| Lonsdaleite | `pureores:lonsdaleite` |

These items are also used as the repair ingredients for their corresponding tool materials and armor materials.

## Mineral dusts

| Item | Registry name |
|---|---|
| Moonstone Dust | `pureores:moonstone_dust` |
| Fire Opal Dust | `pureores:fire_opal_dust` |
| Jadeite Dust | `pureores:jadeite_dust` |
| Ametrine Dust | `pureores:ametrine_dust` |
| Chrysoberyl Dust | `pureores:chrysoberyl_dust` |
| Sapphire Dust | `pureores:sapphire_dust` |
| Black Diamond Dust | `pureores:black_diamond_dust` |
| Lonsdaleite Dust | `pureores:lonsdaleite_dust` |

Dusts are separate items from the refined mineral items. Their exact uses depend on the recipes included with the current version of Pure Ores.

## Item summary

| Category | Number of items | Details |
|---|---:|---|
| Mineral apples | 8 | Golden Apple food component; Rare rarity |
| Mineral carrots | 8 | Golden Carrot food component |
| Refined minerals | 8 | Crafting and repair ingredients |
| Mineral dusts | 8 | Processing and crafting ingredients |
| **Total** | **32** | Miscellaneous items registered by the mod |

## Recipes

The exact recipes for these items may vary by release. Use the in-game recipe book or a recipe-viewer mod to inspect:

- Crafting recipes
- Smelting recipes
- Blasting recipes
- Item uses
- Tool and armor repair uses
- Food recipes
- Dust-processing recipes

The item registration code establishes the items and their food properties, while the recipe data determines how they are obtained and used.