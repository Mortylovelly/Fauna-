# Fix — Modpack Compatibility & Balance

Targeted compatibility, fauna-balancing and stability fixes for the Mortylovelly Minecraft 1.20.1 Fabric modpack.

## Current version

- Minecraft: 1.20.1
- Fabric Loader: 0.19.5
- Fabric API: 0.92.12+1.20.1
- Java bytecode target: 17
- Gradle/Loom runtime: Java 21
- Fix version: 0.4.17

## Big Globe ore compatibility

All Big Globe 5.3.2 ore overrides now live inside Fix's built-in `compat_fixes` resource pack, registered as `ALWAYS_ENABLED`. No separate ore-balancing datapack is required. The pack extends Big Globe's existing Overworld ore tag additively, so the eight vanilla ore entries remain present and five supported Create/Create Nuclear features are registered as additional rock replacers.

### Overworld vanilla ores

The previous v22 datapack balance is now applied by Fix itself:
- Coal and copper chance are an additional 5% lower than v21; compared with v20 the final chance multiplier is 0.665 (33.5% lower).
- Iron, gold, diamond, redstone, lapis and emerald chance are an additional 5% lower than v21; compared with v20 the final chance multiplier is 0.855 (14.5% lower).
- Coal vein average radius: 3.2 (reduced from 3.8); copper: 2.8 (reduced from 3.3).
- Final average radii: iron 2.7, gold 2.6, diamond 2.1, redstone 3.2, lapis 3.7, emerald 2.3.
- Original shallow-entry thresholds and chance progression are retained. The former upper depth cutoffs now clamp to the final configured chance instead of returning zero. Coal/Iron clamp at depth 224; Copper at 224 after depth 16; Gold at 192 after depth 64; Diamond and Redstone at 224 after depth 96/64; Emerald at 224 after depth 32. This keeps veins appearing deep below high mountains without increasing the chance beyond the already configured profile maximum.
- Lapis keeps its ocean/river-only eligibility and minimum depth 32; its depth curve now plateaus after 160 rather than cutting off, so deep underwater/river rock is not silently excluded.
- Emerald still scales with Big Globe hilliness. Ore chances continue to use approximate distance below the local surface; the world-height configuration is not changed.

### Create and Create Nuclear ores

Fix explicitly registers and configures:
- Create Zinc: chance 0.72 in its existing Y band (-63 through 70); average vein radius 2.2.
- Create Nuclear Uranium: original triangular Y profile retained, scaled by 0.72; average radius 1.9.
- Create Nuclear Lead: two independent feature passes, each chance 0.405 in Y=-64..64; average radius 1.8.
- Create Nuclear Autunite: chance 0.0072 in Y=-30..70; average radius 2.8.

The five feature IDs are added through the existing additive `bigglobe:overworld/ores` tag. The feature definitions use the stone/deepslate ore-replaceable tags and the modded blocks supplied by Create and Create Nuclear.

### Nether ores and Ancient Debris

Fix now also overrides Big Globe's existing Nether features while preserving their original biome-tag conditions:
- Nether Gold Less: chance 0.10; Nether Gold More: 0.20.
- Nether Quartz Less: chance 0.10; Nether Quartz More: 0.20.
- Average vein radius: gold 2.5; quartz 2.9.

Both native Ancient Debris selectors (random Y and under-lava) retain their original Y sampling and validity checks; only their attempt gate is set to 5%.

All these overrides are in the mod resource pack, not in the VanillaPlus datapack. They affect newly generated chunks only; already generated chunks are not retroactively populated. Independent ore generators from unrelated mods are not changed unless explicitly integrated here.

## Big Globe fauna compatibility

- Adds Big Globe's four habitable End biomes to Enderman Overhaul's existing End Enderman biome tag.
- Adds Big Globe's End City biome, `bigglobe:end_plains`, to Enderman Overhaul's End Islands Enderman biome tag.
- Keeps Enderman Overhaul's own spawn weights, group sizes, spawn costs, entity behavior and aggression unchanged.
- Does not add Endermen to Big Globe's `bigglobe:the_void` biome.
- These are additive optional biome-tag entries. They do not replace Enderman Overhaul's existing biome tags and remain safe when Big Globe is absent.

## End Remastered loot compatibility

When End Remastered and the relevant YUNG structure mod are installed, Fix adds End Remastered's own loot-table pool to the replacement structure's main treasure chest:

- YUNG's Better Desert Temples: Old Eye in `betterdeserttemples:chests/tomb_pharaoh`.
- YUNG's Better Jungle Temples: Rogue Eye in `betterjungletemples:chests/treasure`.
- YUNG's Better Nether Fortresses: Nether Eye in `betterfortresses:chests/obsidian`.

The bridge reuses End Remastered's own nested loot tables rather than copying or changing their chances. End Remastered's standard vanilla loot-table injections remain untouched. Better Mineshafts continues to use the vanilla abandoned-mineshaft loot table, so Lost Eye remains handled by End Remastered itself.

## World generation boundaries

- No biome redistribution or biome-palette replacement.
- No changes to the vanilla `/locate biome` search.
- No custom mountain selection, mountain frequency, mountain regions or mountain height overrides.
- No terrain, continent, erosion, noise or world-height modifications.
- Tectonic, Traverse and the world's other generation mods remain responsible for biome placement and terrain.
- The previous biome-distribution experiments and their Mixins have been removed from the active mod. The mod metadata does not register a Mixin configuration.

## Fauna deduplication policy

Fix removes only selected duplicate natural-spawn entries while keeping entity registrations, spawn eggs, manual summons and existing entities.

Current preferences include:
- Alex's Mobs Continued over Naturalist for bear, catfish, elephant, rhinoceros and rattlesnake.
- Critters and Companions over Faunify for dragonflies, ladybugs, beetles, leaf insects, roly-polies, stick bugs and weevils.
- Naturalist over Hybrid Birds for ducks.
- Friends&Foes over Ecologics for the Mob Vote-style crab.

## Stability and compatibility

- Repairs missing default attributes for selected Faunify entities.
- Removes the known broken Naturalist Delight cattail recipe when it references the removed `naturalist:cattail`.
- Includes targeted YUNG's Cave Biomes / Cave Biomes Delight loot-table compatibility data.
- Does not change Tectonic parameters, SkyLimitless world-height settings, Better Caves configuration, or C2ME/VMP/ServerCore threading.

## Runtime logging

The mod no longer emits biome-grid, biome-hook, biome-statistics or mountain/world-generation diagnostic messages. Only compatibility, fauna and relevant startup messages remain.

## Development

Build with:

```text
gradle build --no-daemon
```

GitHub Actions runs Gradle/Loom on Java 21 because Loom 1.17.21 requires that runtime. Java source and bytecode compatibility remain Java 17 (`options.release = 17`).
