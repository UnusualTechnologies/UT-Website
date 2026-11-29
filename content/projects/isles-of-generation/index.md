---
title: "Isles of Generation"
type: "projects"
status: live
project_type: "Prototype"
tags:
  - "ai"
  - "game"
  - "procedural-generation"
  - "unity"
  - "webgl"
prominence: 18
featured_image: "/images/projects/isles-of-generation.webp"
banner_image: "/images/projects/banners/isles-of-generation.webp"

overview: "As an in-house R&D project, we built Isles of Generation, a 2D Unity prototype you can play in the browser that generates whole open-world maps on its own, with terrain, biomes, rivers, villages and roads, using Perlin noise, Poisson disc sampling and A* pathfinding."

try_it:
  links:
    - label: "Play it now"
      url: "https://web-apps.unusualtechnologies.com/procedural-world-generator/index.html"

technologies: ["Unity", "C#", "WebGL", "Procedural Generation", "Perlin Noise", "Poisson Disc Sampling", "A* Pathfinding"]

overview_video_id: "Fe8Ajccx77c"
key_facts:
  - label: "Who it's for"
    value: "In-house R&D into world generation for open-world games such as Minecraft, Terraria and Dwarf Fortress"
  - label: "Our role"
    value: "Research, algorithm design and development"
  - label: "Platform"
    value: "Unity and C#, 2D, playable in the browser (WebGL)"
  - label: "Generates"
    value: "Landmasses, biomes, rivers, villages, roads and trees"
  - label: "Algorithms"
    value: "Perlin noise, Poisson disc sampling, A* pathfinding"
---

{{% carousel title="Worlds made by the generator" %}}
![Procedurally generated island map with beaches, forests, a mountain range with a snowy peak and village markers.](/images/projects/Screenshot-2023-06-30-154448.png "A generated island")
![Map of a large generated island with three snow-capped mountain ranges, varied biomes, beaches and scattered villages.](/images/projects/Screenshot-2023-06-30-160452.png "A large world")
![Generated terrain showing several biomes side by side: pine forest, snowy tundra, dry plains, a beach and the ocean.](/images/projects/Screenshot-2023-06-30-152540.png "Biomes from temperature and moisture")
![Top-down tiles of a narrow river flowing from a pine forest across a sandy beach into the sea.](/images/projects/Screenshot-2023-06-30-152126.png "A river joining the ocean")
![Top-down view of a generated village of stone buildings on a road grid, surrounded by green and pink blossom trees.](/images/projects/Screenshot-2023-06-30-152201.png "A village in the forest")
![Top-down view of a generated village of stone buildings and roads beside a beach and the open sea.](/images/projects/Screenshot-2023-06-30-152331.png "A seaside village")
![A generated stone path winding through a forest of green and pink blossom trees, placed with Poisson disc sampling.](/images/projects/Screenshot-2023-06-30-152427.png "A path through a forest")
{{% /carousel %}}

![C# code from the Isles of Generation Unity project assigning tiles and biome colours from height, temperature and moisture maps.](/images/projects/code-768x350.png "Part of the world-generation code")

<!-- writeup -->

## The brief

Open-world games such as Minecraft, Terraria and Dwarf Fortress don't hand-build their worlds: they generate them. Designing large, varied and believable landscapes by hand takes a great deal of time, so we set out to learn how procedural generation produces realistic game worlds, and to build one ourselves.

The goal was a generator that could make everything from scratch: landmasses, biomes, rivers, villages and the roads between them, each world different but internally consistent. We built it in 2D to keep the focus on the algorithms. The same principles can be used to build a 3D landscape.

## What we built

A 2D prototype in Unity and C#, which runs in the browser, that generates a complete island world each time:

- **Terrain** from Perlin noise, layered in octaves to give a varied, natural-looking height map.
- **Biomes** from two further noise maps for temperature and moisture. Hot, wet areas become rainforest; cold, dry ones become tundra.
- **Rivers** that follow gravity, starting in the mountains and flowing downhill to the sea.
- **Villages** laid out by their own rules, as a grid of roads and buildings.
- **Roads** that wind between towns using A* pathfinding, steering around difficult biomes such as mountains.
- **Trees** placed with Poisson disc sampling, which spreads them evenly and avoids the odd clumps that purely random placement creates.

## One algorithm per job

Each part of a world needed a different technique. Noise is good at terrain and climate, but it can't plan a village or route a road. Pathfinding finds sensible routes but knows nothing about where a river should run. The prototype shows how to combine several algorithms, each chosen for one job, so that the results agree with each other: rivers reach the sea, roads avoid mountains, and forests sit in climates that suit them.

## Technology

| Part | Technology |
|---|---|
| Engine | Unity, C# |
| Terrain and climate | Perlin noise in octaves; separate temperature and moisture maps |
| Roads | A* pathfinding |
| Trees | Poisson disc sampling |
| Delivery | WebGL, playable in the browser |

## Questions

**What is procedural generation?**
Making game content with algorithms instead of by hand. The designer writes the rules; the computer builds a new world from them every time.

**Does it only work in 2D?**
This prototype is 2D, but the same methods (noise for terrain and climate, pathfinding for routes, even spacing for objects) can be used to build 3D worlds.

**Can Unusual Technologies build games for the web?**
Yes. We build games that run in the browser with nothing to install. See also [Synergy](/projects/synergy/), another in-house prototype.
