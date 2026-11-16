# Changelog

All notable changes to Planet World follow this file. Format roughly follows
[Keep a Changelog](https://keepachangelog.com/).

## [3.0.0] — 2026-10-30

Planet World is now a world type you pick when creating a world, instead of an
override of the vanilla overworld generator. Worlds made by an earlier version
keep their explored chunks, but unvisited areas now generate vanilla terrain, so
the boundary is a visible seam; play an old save on the version that created it.

- **Choose it from the world type list.** The preset lives at
  `planet_world:cosmos` and adds itself to the normal world type list.
- **No vanilla overrides.** The mod no longer replaces
  `minecraft:worldgen/noise_settings/overworld.json` or the vanilla normal preset,
  so it can be installed next to other world mods without fighting over the
  overworld.
- **Scoped to its own dimension type.** The worldshape only applies to worlds
  created with this preset (`required_dimension_types`), so vanilla and other
  worlds are left alone.
- **Each planet brings its own creatures.** Monsters and animals follow the
  planet's biome instead of one shared list: the frost planet gets strays, the
  desert husks, the ember and volcanic planets magma cubes and ghasts, the
  mushroom planet no monsters at all, and the crystal planet only endermen.
- **Two landmarks dot the planets.** A crashed observatory stands on the stone,
  crystal, dead and frost planets, and a stone altar on the verdant, jungle,
  mushroom, desert, ember and volcanic ones. Both rest on the surface instead of
  being buried.
- **The End is reachable.** Strongholds now generate under the planets, so an eye
  of ender leads to one and its portal room holds all twelve frames.
- **Oak trees no longer place beehives.** A beehive on the planets could stall
  world generation; the trees now use their own feature without them.
- **Requires Isekai API 3.0.0.**

## [1.0.0] — 2026-09-05

First release. The overworld becomes an infinite field of orbiting planets, each one
a distinct biome, tiled endlessly through a starlit void.

- **Which planet gets which biome now varies with the world seed.** Requires Isekai
  API 2.1.0, where `isekai_api:noise_threshold` combines its JSON `seed` with the
  world seed instead of always evaluating at seed 0.
- **Planet shape varies with the world seed too.** A vanilla `minecraft:noise` term,
  `planet_world:planet_relief`, carves the surface of every planet inward by up to
  3 blocks. It is added outside the tiling, so copies of the same planet in different
  regions get different surfaces.
