# Fix — Modpack Compatibility & Balance

Targeted compatibility, fauna-balancing and stability fixes for the Mortylovelly Minecraft 1.20.1 Fabric modpack.

## Current version

- Minecraft: 1.20.1
- Fabric Loader: 0.19.5
- Fabric API: 0.92.12+1.20.1
- Java bytecode target: 17
- Gradle/Loom runtime: Java 21
- Fix version: 0.4.24

## Big Globe ore compatibility

All Big Globe 5.3.2 ore overrides now live inside Fix's built-in `compat_fixes` resource pack, registered as `ALWAYS_ENABLED`. No separate ore-balancing datapack is required. The pack extends Big Globe's existing Overworld ore tag additively, so the eight vanilla ore entries remain present and five supported Create/Create Nuclear features are registered as additional rock replacers.

### Overworld vanilla ores

The current ore balance remains inside Fix's built-in `compat_fixes` resource pack. Fix 0.4.23 restores the original Overworld Lapis ocean/river eligibility while retaining its smooth depth fade-in, and moves Overworld diamonds to an absolute deep-Y distribution so high mountains no longer lift their spawn range. Create Nuclear Uranium is moved into the same deep Y band.

- Coal and iron chance curves are multiplied by 0.82 (a 2.5% increase relative to 0.4.19); copper and lapis remain at 0.80.
- Diamond chance retains its ×1.15 multiplier, but now uses absolute Y instead of distance below the local surface: its chance smoothly starts at Y=-70, ramps in through Y=-86, and increases toward its configured maximum at Y=-150. It no longer receives a high-altitude boost from mountains. Redstone and gold remain at ×0.95; copper, gold, redstone and emerald keep their existing smooth shallow-depth ramps.
- Emerald is unchanged, including its Big Globe hilliness multiplier.
- Current maximum chance: coal 0.294462; iron 0.196308; copper 0.133; gold 0.09747; diamond 0.0688275; redstone 0.146205.
- Overworld Lapis is again restricted to the original Big Globe locations: ocean floors and rivers. Its chance still ramps smoothly from zero at local depth 0 to the former starting value at depth 32, then reaches a maximum of 0.08208 after depth 160. The ×0.80 multiplier and reduced sphere radii are unchanged.
- The previous upper-depth clamps remain in place for coal/iron (224), copper (224 after depth 16), gold (192 after depth 64), redstone (224 after depth 64), emerald (224 after depth 32), and Lapis (160 after depth 32). The smooth local-depth fade-ins for copper, Lapis, Emerald, Gold and Redstone remain. Diamond is the exception: it now uses absolute Y from -70 to -150, independent of mountain surface height.
- Current Overworld average radii: coal 2.6, iron 2.2, copper 2.5, diamond 1.7, gold 2.5, redstone 2.8, lapis 3.0, emerald 2.2. Lapis min/max/average remain 2.0/5.5/3.0; ocean/river eligibility is restored and its smooth depth fade-in is retained.

### Create and Create Nuclear ores

Fix explicitly registers and configures five supported Create/Create Nuclear ore feature passes. Fix 0.4.20 reverses the earlier 5% chance reduction for these five feature passes, returning them to their pre-0.4.18 chance values. Their 0.4.19 sphere radii, existing Y bands, triangular profile, seeds and replacement blocks remain unchanged:

- Create Zinc: chance 0.72 in its existing Y band (-63 through 70); average radius 2.1.
- Create Nuclear Uranium: chance 0.72 with a smooth triangular Y profile from -150 to -70, peaking across -130..-90; average radius 1.8.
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

Both native Ancient Debris selectors retain their original Y sampling and validity checks. The full-height random-Y selector keeps its 5% attempt gate. The under-lava selector is reduced to 0.05% because its much shorter Y range (lava level 64 or 128 versus the 512-block Nether height) concentrates attempts near the floor; this leaves only a small additional amount near the bottom instead of a second full-strength source. Big Globe implements this as a script placing a single block rather than a spherical `bigglobe:ore` feature, so there is no sphere radius to reduce.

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


### Fix 0.4.23 deep-ore boundaries

- Overworld diamond generation is driven by absolute Y, not the local mountain surface. The smooth chance ramp begins at Y=-70 and rises over 16 blocks; the depth curve then increases toward the bottom of the configured Overworld range, reaching the existing maximum at Y=-150. The separate Big Globe floating-island diamond feature is also gated against generation above Y=-70.
- Create Nuclear Uranium is moved from its former Y=-64..64 profile to a smooth triangular distribution across Y=-150..-70. Its peak chance remains 0.72 and its average radius remains 1.8.
- Overworld Lapis once again uses Big Globe's original ocean-floor / river-only eligibility. The 0–32 local-depth fade-in is retained, as are its ×0.80 chance multiplier and reduced 2.0/5.5/3.0 radius values.


### Fix 0.4.24 — reduce bottom-heavy Ancient Debris

- The regular full-height random-Y selector is unchanged at 5%.
- The under-lava selector's gate is reduced from 5% to 0.05% (0.0005), while its original two-random-number minimum Y distribution, lava-level bound, validity checks and placement feature are preserved.
- Big Globe 5.3.2 uses lava levels 64 and 128 for the relevant Nether bubble types. Against the 512-block Nether height, the short under-lava sampling interval made its equal 5% gate disproportionately dense near minY. The lower gate leaves an estimated ~4–8% extra attempt density at the floor relative to the unchanged full-height selector, depending on lava level; this is a formula-based estimate, not an in-game measurement.
- No Overworld ores, Nether Gold/Quartz/Sulfur, world heights, terrain settings or other selectors changed.
