## Overview

Pure Ores is a "micro-mod" designed to expand Minecraft's mining and gear progression without bloating the game. It adds **8 distinct mineral sets**, each complete with its own **tools, weapons, and armor**. The mod emphasizes player choice: every ore has an integer gamerule that lets you scale its spawn rate from 0% (disabled) to 100% (default) — or anywhere in between — straight from the `/gamerule` command.

The mod is intended to be used alongside my other micro-mods, allowing you to curate exactly which features you want in your pack.

---

## The 8 Tool Sets

Each mineral set provides a full suite of tools (sword, pickaxe, axe, shovel, hoe). The table below places **all vanilla tool materials and all Pure Ores tool materials on a single progression line** so you can see exactly where each modded set sits relative to the tools you already know.

### How to Read "Mining Level"

Mining level determines **which blocks a pickaxe can successfully drop**. It works on a tier system, and each tier can mine everything the tiers below it can mine:

| Mining Level | Can mine… | Cannot mine… |
|---|---|---|
| **Wood** | Stone, coal ore, and other wood-tier blocks | Iron ore and anything higher |
| **Stone** | Iron ore, copper ore, lapis lazuli ore, etc. | Gold ore, diamond ore, redstone ore, emerald ore |
| **Iron** | Gold ore, diamond ore, redstone ore, emerald ore (the "iron-level blocks") | Obsidian, ancient debris (the "diamond-level blocks") |
| **Diamond** | Obsidian, ancient debris, and everything below | — (top vanilla tier) |
| **Netherite** | Everything a diamond pickaxe can mine | — (functionally identical to Diamond in vanilla) |

### Full Progression Table

**Vanilla materials are bolded** so they stand out from the modded sets.

| Tool Set | Closest Vanilla Tier | Mining Level | Durability | Mining Speed | Attack Damage | Enchantability | Repair Material |
|---|---|---|---|---|---|---|---|
| **Wooden** *(Vanilla)* | — | Wood | 59 | 2.0 | 0.0 | 15 | Planks |
| **Golden** *(Vanilla)* | — | Wood | 32 | 12.0 | 0.0 | 22 | Gold Ingot |
| **Stone** *(Vanilla)* | — | Stone | 131 | 4.0 | 1.0 | 5 | Cobblestone |
| **Iron** *(Vanilla)* | — | Iron | 250 | 6.0 | 2.0 | 14 | Iron Ingot |
| Moonstone | Iron | Iron | 419 | 6.0 | 2.2 | 16 | Moonstone |
| Fire Opal | Iron | Iron | 521 | 6.0 | 2.4 | 12 | Fire Opal |
| Jadeite | Iron | Iron | 636 | 7.0 | 2.4 | 18 | Jadeite |
| Ametrine | Iron | Iron | 762 | 8.0 | 2.6 | 22 | Ametrine |
| Chrysoberyl | Iron | Iron | 899 | 7.0 | 2.6 | 22 | Chrysoberyl |
| Sapphire | Iron → Diamond (bridging) | Iron | 1204 | 8.0 | 2.8 | 14 | Sapphire |
| **Diamond** *(Vanilla)* | — | Diamond | 1561 | 8.0 | 3.0 | 10 | Diamond |
| Black Diamond | Diamond | Diamond | 1786 | 10.0 | 3.6 | 12 | Black Diamond |
| **Netherite** *(Vanilla)* | — | Netherite | 2031 | 9.0 | 4.0 | 15 | Netherite Ingot |
| Lonsdaleite | Netherite (superior) | Netherite | 2467 | 14.0 | 4.4 | 25 | Lonsdaleite |

*Attack Damage shown is the tool material's attack-damage attribute (added on top of the base weapon damage). Vanilla reference values for the material bonus are Wood 0.0, Gold 0.0, Stone 1.0, Iron 2.0, Diamond 3.0, Netherite 4.0.*

### Analysis of Each Set

- **Moonstone:** Slightly more durable than iron (419 vs. 250) with a touch more attack damage and the same mining speed. Enchantability 16 makes it a good early enchanting target.
- **Fire Opal:** Between iron and diamond in durability. Lower enchantability (12) means fewer enchantment options, but the base stats are respectable.
- **Jadeite:** Higher durability (636) and faster mining (7.0) than iron, with excellent enchantability (18).
- **Ametrine:** The best of the iron-tier sets. Durability (762) and speed (8.0) match diamond, and enchantability is a massive 22.
- **Chrysoberyl:** Similar to Ametrine with slightly lower mining speed (7.0) but the same 22 enchantability.
- **Sapphire:** The bridge between iron and diamond tiers. Durability (1204) is lower than diamond, but mining speed (8.0) and attack damage (2.8) are competitive, and enchantability (14) beats diamond's 10.
- **Black Diamond:** A true diamond-tier set and then some. Durability (1786), mining speed (10.0), and attack damage (3.6) all beat vanilla diamond. The trade-off is lower enchantability (12).
- **Lonsdaleite:** The endgame set. It surpasses Netherite in **every single stat**: durability (2467 vs. 2031), mining speed (14.0 vs. 9.0), attack damage (4.4 vs. 4.0), and enchantability (25 vs. 15).

---

## Where to Find the Ores

All ore generation is handled through world generation, and each mineral has a specific Y-level range and dimension. The mod uses the `UNDERGROUND_DECORATION` step for Overworld ores so they can replace diorite and granite, and `UNDERGROUND_ORES` for Nether and End ores.

| Ore | Dimension | Y-Level Range | Veins per Chunk | Notes |
|---|---|---|---|---|
| **Moonstone** | Overworld | 0 to 60 | 48 | Very common, similar to iron distribution. |
| **Fire Opal** | Nether | 32 to 80 | 8 | Only found in the Nether. |
| **Jadeite** | Overworld | -20 to 40 | 41 | Spawns in the same range as many common ores. |
| **Ametrine** | End | 48 to 72 | 4 | Only found in the End. |
| **Chrysoberyl** | Overworld | -40 to 20 | 37 | Deepslate level. |
| **Sapphire** | Overworld | -50 to 0 | 4 | Rare-ish, deep underground. |
| **Black Diamond** | Overworld | -64 to -40 | 50 | Extremely deep, near bedrock. Can be found near gravel deposits, only. Despite the high vein count, the narrow Y-range makes it challenging. |
| **Lonsdaleite** | Overworld (Surface) | World Surface | Rarity: 280 | **Meteorite.** Not a traditional ore — spawns as a rare surface meteorite structure. Rarity 280 means roughly 1 in 280 chunks contains a meteorite. |

**Additional Ores (no tool set):**
- **Serpentinite:** Overworld, Y -20 to 40, 2 veins per chunk. Decorative stone.
- **Mica Schist:** Overworld, Y -40 to 20, 2 veins per chunk. Decorative stone.

---

## Armor Sets

Each of the 8 minerals also provides a full armor set (helmet, chestplate, leggings, boots). Vanilla armors are included for comparison.

| Armor Set | Helmet | Chestplate | Leggings | Boots | Enchantability | Toughness | Knockback Res. |
|---|---|---|---|---|---|---|---|
| **Leather** *(Vanilla)* | 1 | 3 | 2 | 1 | 15 | 0.0 | 0.0 |
| **Golden** *(Vanilla)* | 2 | 5 | 3 | 1 | 25 | 0.0 | 0.0 |
| **Chainmail** *(Vanilla)* | 2 | 5 | 4 | 1 | 12 | 0.0 | 0.0 |
| **Iron** *(Vanilla)* | 2 | 6 | 5 | 2 | 9 | 0.0 | 0.0 |
| Moonstone | 2 | 6 | 5 | 3 | 22 | 0.4 | 0.0 |
| Fire Opal | 3 | 6 | 5 | 3 | 10 | 0.6 | 0.0 |
| Jadeite | 3 | 6 | 5 | 3 | 20 | 0.8 | 0.0 |
| Ametrine | 3 | 7 | 5 | 3 | 20 | 1.0 | 0.0 |
| Chrysoberyl | 3 | 7 | 5 | 3 | 18 | 1.2 | 0.0 |
| Sapphire | 3 | 7 | 6 | 3 | 22 | 1.6 | 0.0 |
| **Diamond** *(Vanilla)* | 3 | 8 | 6 | 3 | 10 | 2.0 | 0.0 |
| Black Diamond | 3 | 8 | 6 | 3 | 12 | 2.4 | 0.1 |
| **Netherite** *(Vanilla)* | 3 | 8 | 6 | 3 | 15 | 3.0 | 0.1 |
| Lonsdaleite | 4 | 8 | 6 | 4 | 25 | 3.4 | 0.2 |

**Takeaways:**
- Moonstone through Chrysoberyl are iron-armor equivalents with progressively better toughness and enchantability.
- Sapphire sits just below diamond armor, with better leggings (6 vs. 6 — tied) and enchantability but lower toughness.
- Black Diamond edges out diamond armor with higher toughness and a point of knockback resistance.
- Lonsdaleite is strictly superior to netherite armor: +1 helmet, +1 boots, +0.4 toughness, +0.1 knockback resistance, and +10 enchantability.

---

## Configuration

Pure Ores uses **integer gamerules** instead of a config file. Each ore has its own rule that controls its **spawn rate as a percentage**. The default value is `100`, meaning 100% of the configured vein attempts will succeed. Setting the rule to `0` disables the ore entirely; setting it to `25` makes it four times rarer than default.

Gamerule names use strict `pureOres` camel-case (not lowercase/underscored):

| Ore | Gamerule Name | Type | Default | Effect |
|---|---|---|---|---|
| Moonstone | `pureOresMoonstoneOreGen` | Integer | 100 | Spawn rate % |
| Fire Opal | `pureOresFireOpalOreGen` | Integer | 100 | Spawn rate % |
| Jadeite | `pureOresJadeiteOreGen` | Integer | 100 | Spawn rate % |
| Ametrine | `pureOresAmetrineOreGen` | Integer | 100 | Spawn rate % |
| Chrysoberyl | `pureOresChrysoberylOreGen` | Integer | 100 | Spawn rate % |
| Sapphire | `pureOresSapphireOreGen` | Integer | 100 | Spawn rate % |
| Black Diamond | `pureOresBlackDiamondOreGen` | Integer | 100 | Spawn rate % |
| Lonsdaleite (Meteorite) | `pureOresLonsdaleiteMeteoriteGen` | Integer | 100 | Spawn rate % |

**Examples:**
- Disable Sapphire generation: `/gamerule pureOresSapphireOreGen 0`
- Make Black Diamond half as common: `/gamerule pureOresBlackDiamondOreGen 50`
- Restore an ore to default: `/gamerule pureOresJadeiteOreGen 100`

You can also break recipes with a datapack if you want to "disable" an item without removing the ore.