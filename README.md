# Fix — Modpack Compatibility & Balance

Targeted compatibility, fauna-balancing and stability fixes for the Mortylovelly Minecraft 1.20.1 Fabric modpack.

## Current version

- Minecraft: 1.20.1
- Fabric Loader: 0.19.5
- Fabric API: 0.92.12+1.20.1
- Java bytecode target: 17
- Gradle/Loom runtime: Java 21
- Fix version: 0.4.22

## Big Globe ore compatibility

All Big Globe 5.3.2 ore overrides now live inside Fix's built-in `compat_fixes` resource pack, registered as `ALWAYS_ENABLED`. No separate ore-balancing datapack is required. The pack extends Big Globe's existing Overworld ore tag additively, so the eight vanilla ore entries remain present and five supported Create/Create Nuclear features are registered as additional rock replacers.

### Overworld vanilla ores

The current ore balance remains inside Fix's built-in `compat_fixes` resource pack. Fix 0.4.22 adds a small further increase to Overworld diamond chance and noticeably reduces Lapis sphere sizes in both the Overworld and End-island feature sets; other chance curves and eligibility conditions remain unchanged.

- Coal and iron chance curves are multiplied by 0.82 (a 2.5% increase relative to 0.4.19); copper and lapis remain at 0.80.
- Diamond chance remains multiplied by 1.15 (a further 9.52% increase relative to 0.4.20); redstone and gold remain at 0.95. The shallow starts of copper, diamond, gold, redstone and emerald now ramp up smoothly instead of switching from zero directly to their base chance.
- Emerald is unchanged, including its Big Globe hilliness multiplier.
- Current maximum chance: coal 0.294462; iron 0.196308; copper 0.133; gold 0.09747; diamond 0.0688275; redstone 0.146205.
- Lapis now generates across ordinary Overworld land as well as oceans and rivers; the old ocean/river-only gate was removed. Its chance ramps gradually from zero at local depth 0 to the former starting value at depth 32, then plateaus at a maximum of 0.08208 after depth 160. The ×0.80 multiplier is unchanged.
- The previous upper-depth clamps remain in place: coal/iron 224, copper 224 after depth 16, gold 192 after depth 64, diamond 224 after depth 96, redstone 224 after depth 64, emerald 224 after depth 32, and lapis 160 after depth 32. Chances plateau at their configured maxima rather than cutting off beneath tall mountains. The lower-depth starts for copper (0–16), lapis/emerald (0–32), gold/redstone (32–64) and diamond (64–96) now use a linear fade-in, avoiding a sudden zero-to-base chance edge.
- Current Overworld average radii: coal 2.6, iron 2.2, copper 2.5, diamond 1.7, gold 2.5, redstone 2.8, lapis 3.0 (was 3.6), emerald 2.2. Lapis min/max/average are reduced to 2.0/5.5/3.0; its chance and ocean/river eligibility are unchanged.

### Create and Create Nuclear ores

Fix explicitly registers and configures five supported Create/Create Nuclear ore feature passes. Fix 0.4.20 reverses the earlier 5% chance reduction for these five feature passes, returning them to their pre-0.4.18 chance values. Their 0.4.19 sphere radii, existing Y bands, triangular profile, seeds and replacement blocks remain unchanged:

- Create Zinc: chance 0.72 in its existing Y band (-63 through 70); average radius 2.1.
- Create Nuclear Uranium: original triangular Y profile retained, scaled by 0.72; average radius 1.8.
- Create Nuclear Lead: two independent feature passes, each chance 0.405 in Y=-64..64; average radius 1.7.
- Create Nuclear Autunite: chance 0.0072 in Y=-30..70; average radius 2.7.

The five feature IDs are added through the existing additive `bigglobe:overworld/ores` tag. The feature definitions use the stone/deepslate ore-replaceable tags and the modded blocks supplied by Create and Create Nuclear.

### Big Globe End-island ores and Nether sulfur

Fix also overrides Big Globe's other spherical ore features so their radius is consistent across the dimensions:
- End/island feature set: Iron average radius 2.8 (was 3.5), Copper 3.4 (3.5), Gold 2.9 (3.0), Diamond 1.8 (2.5), Emerald 2.4 (2.5), Lapis 3.3 (was 3.9), Redstone 3.2 (was 3.4). Overworld Redstone min/max/average are now 1.9/6.2/2.8. End-island Lapis min/max/average are 2.4/6.2/3.3; End-island Redstone min/max/average are reduced to 2.3/7.2/3.2 (was 2.4/7.6/3.4); both chance scripts are unchanged. End-island Coal uses the already-overridden `bigglobe:overworld/ores/coal` feature.
- Big Globe Nether Sulfur Less/More: average radius 3.8 (was 4.0); the upper radius for Sulfur More is capped at 11.4 (was 12).
- These additions copy the Big Globe 5.3.2 configured features and change only `config.radius`. Their seeds, block mappings, chance scripts and biome-tag eligibility are preserved.

### Nether ores and Ancient Debris

Fix now also overrides Big Globe's existing Nether features while preserving their original biome-tag conditions:
- Nether Gold Less: chance 0.10; Nether Gold More: 0.20.
- Nether Quartz Less: chance 0.10; Nether Quartz More: 0.20.
- New average sphere radii: Nether Gold 2.4 (was 2.5); Nether Quartz 2.8 (2.9). Maximum radii are also slightly reduced to limit oversized spheres.

Both native Ancient Debris selectors (random Y and under-lava) retain their original Y sampling and validity checks; only their attempt gate is set to 5%. Big Globe implements this as a script placing a single block rather than a spherical `bigglobe:ore` feature, so there is no sphere radius to reduce.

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
