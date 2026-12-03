# VoxelGame

**Game engine** · started 3 November 2026 · Rust · wgpu

### An infinite world, tested like a product.

A native Windows voxel sandbox with infinite streamed worlds, shadows, weather, survival systems and a whole ocean of biomes. Releases pass an automated in-game screenshot test.

## The problem

A game this size breaks in ways you only see by playing: a rendering regression, a corrupted save, a hitch as new terrain streams in. I wanted every release checked before I ever launched it.

## Screenshots

![A blocky voxel seabed seen from above, with pale coral clusters and kelp in shallow blue water, and a sandy island with one pine tree at the upper right.](screenshots/01-aerial-coast.webp)
*Rocky coast, from the release tour*

![A dark underwater voxel reef floor of orange and brown blocks, with tall red coral stalks and orange coral fans, fading into deep blue darkness.](screenshots/02-twilight-reef.webp)
*Twilight reef biome*

![Tall cream-coloured lattice columns rise from a speckled sandy voxel floor inside a dim cavern.](screenshots/03-glass-sponge-grounds.webp)
*Glass sponge grounds*

![A close view of a rocky underwater coast: purple and grey stone blocks, white-and-orange fan corals and a staircase of dark blue ore blocks under sunlit water.](screenshots/04-rocky-coast-reef.webp)
*Rocky coast with flame coral*

![A top-down map of a generated world in flat colours: green forests and white snow caps on land, yellow sand, pink reef zones and dark blue deep ocean.](screenshots/05-biome-map.webp)
*Biome map of one generated world*

## What it does

- **Infinite streamed worlds.** Terrain generates and meshes in the background as you move. Edits persist, and saves are atomic, so a crash never corrupts a world.
- **A full renderer.** Shadows, ambient occlusion, a day and night cycle, water and weather, written in WGSL on wgpu.
- **Survival and engineering.** Crafting, tools with tiers and wear, smelting, health and hunger, and creatures that hunt by line of sight and path finding.
- **A release that tests itself.** Every release flies an automated tour through generated worlds and saves screenshots of each biome.

## How it works

**Generate** (biomes and terrain) → **Mesh** (in the background) → **Render** (shadows, water, weather) → **Tour** (screenshots every release)

## Under the hood

My first and largest project, and the one the whole agent process grew out of. It is a voxel sandbox written in Rust on wgpu, with infinite worlds that generate and mesh in the background as you move, persistent edits and atomic saves.

The renderer has shadows, ambient occlusion, a day and night cycle, water and weather. On top sit survival systems (crafting, tools with tiers and wear, smelting, health and hunger, creatures with line-of-sight path finding) and engineering mechanics. The 0.4 release added an ocean with its own biomes, from reefs to ice shelves.

Every release runs an automated in-game tour that flies through generated worlds and saves screenshots, so a rendering regression shows up before I play it.

## By the numbers

| | |
|---|---|
| **~351k** | lines of Rust, incl. tests |
| **2,434** | commits in November |
| **v0.4.1** | latest release, 26 Nov |
| **51** | preview screenshots across three worlds |

*The process I later packaged as agent-kit grew out of this project.*

## In this repository

- **Download:** the Windows build of VoxelGame 0.4.1 is on the [Releases](../../releases) page (zip plus SHA-256 checksum). Unzip and run `VoxelGame.exe`.
- [CHANGELOG-0.4.md](CHANGELOG-0.4.md): what changed in 0.4.0 (Aquatic Oases Update) and 0.4.1.

## About this repository

This is a public showcase. The source code lives in a private repository; this repo shows what the project delivers: screenshots, sample outputs and release notes.

More on the project: [https://portfolio.mat2s.com/projects/voxelgame/](https://portfolio.mat2s.com/projects/voxelgame/)

Built by Mat ([GitHub](https://github.com/mat-1-0)). All rights reserved unless a LICENSE file says otherwise.
