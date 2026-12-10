# PZA's Major Mesh Fixes

Author: **PZA** · Licence: **GPLv3**

> **Current version: 0.2.0** (2026-12-04) · Steam Workshop: https://steamcommunity.com/sharedfiles/filedetails/?id=3845751704
> 0.2.0: Assassin's Rags no longer clip through Samurai Clothpants at the waist (male and female, Kenshi and Meitou).

Surgical body-clipping fixes, dedicated female armour fits, and coat-overlap leg meshes for vanilla Kenshi — shipped as one `.mod` + `.mesh` pack that works natively in **both original Kenshi and Meitou**.

## Before / After Comparisons (Meitou 0.22.1)

### Female Armour Fits (`male_on_f` vanilla records)
Vanilla pointed the female slot of several armours straight at the male mesh, causing chest/chin clipping on female characters. Major Mesh Fixes generates dedicated female-fitted meshes (`pza_mmf_*_F.mesh`) and updates `mesh female`:

![Padded Leather Jacket (Female) Before / After](media/compare_female_padded_jacket.png)
![Sandogasa (Female) Before / After](media/compare_female_sandogasa.png)

### Armour-over-Armour Overlap Meshes (Legs under Longcoats / Chestplates)
Kenshi and Meitou both support vanilla's `overlap mesh` / `overlap items` swap, which vanilla only wired up on 2 leg items. Major Mesh Fixes wires `Ancient Samurai Legplates` to vanilla's thinned meshes and adds thinned, plate-collapsed overlap meshes for bulky leg armours when worn under longcoats, dustcoats, or chestplates:

![Armoured Rag Skirt + Longcoat Before / After](media/compare_overlap_rag_skirt.png)
![Crab Trousers + Longcoat Before / After](media/compare_overlap_crab_trousers.png)
![Plated Drifter's Leather Pants + Longcoat Before / After](media/compare_overlap_plated_drifter.png)

## What's included in v0.1.0
- **7 new female-fitted variants (`male_on_f`):** `Padded Leather Jacket`, `Sandogasa`, `Crab Helmet`, `Skeleton Mask`, `Crab Shoes`, `Human Skin`, `Human Skin Suit`.
- **31 vanilla headgear body-clipping fixes:** surgical in-place vertex push-out preserving every Ogre chunk, normal, UV, tangent, binormal, and bone weight bit-for-bit (`Ashland Hat F`, `Ashlander Stormgoggles F`, `Tagelmust`, `Chainmail Tagelmust`, `Bandana`, `Tricorn Hat`, `Paladin's Heavy Hachigane`, `Hachigane`, `Wool Hat`, `Police Helmet`, `Swamp Ninja Mask`, `Kusari Zukin`, `Rattan Hat`, `Iron Hat`, `Visored Helmet`, `Karuta Zukin`, `Armoured Hood`, `Masked Helmet`, `Straw Hat`, `Crab Helmet M`).
- **2 Hive shirt fixes:** `Hiver Chain Shirt` (plus Blackened/Rusted variants) and `Leather Hive Vest` fitted against the Hive Worker body.
- **7 `overlap mesh` / `overlap items` sets** (under `Longcoat`, `Dustcoat`, `Sleeveless Longcoat`, `Sleeveless Dustcoat`, `Holy Chest Plate`, `Plate Jacket`, `White Plate Jacket`): `Ancient Samurai Legplates`, `Plated Drifter's Leather Pants`, `Crab Trousers`, `Hack Stopper Pants`, `Armoured Rag Skirt` (both variants), and `Drifter's Leather Pants`.

## Compatibility
- Works in **both original Kenshi and Meitou** (pure `.mod` + `.mesh` pack, no code mod required).
- Safe to add or remove mid-save.
- New female variants and overlap meshes use a `pza_mmf_` prefix so they never collide with other mesh mods.

## Credits & Inspiration
Inspired by **Minor Mesh Fixes** (oi__io) and **Fixing Clipping Issues**. All detectors, binary mesh patchers, and generated meshes are original work by PZA; no third-party meshes or mod files are copied.
