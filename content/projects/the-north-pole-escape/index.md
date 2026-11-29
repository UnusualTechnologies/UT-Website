---
title: "The North Pole Escape"
type: "projects"
status: live
project_type: "In-house"
tags:
  - "game"
  - "unity"
  - "webgl"
prominence: 5
featured_image: "/images/projects/north-pole-escape.webp"
banner_image: "/images/projects/banners/the-north-pole-escape.webp"

overview: "As an in-house project, we built The North Pole Escape, an illustrated Christmas escape-room game in Unity for families to play together on one screen, and with it a set of reusable Unity tools for making more escape-room games quickly."

try_it:
  text: "Coming Soon"

technologies: ["Unity", "C#", "WebGL", "Puzzle design", "Escape room", "Cooperative play"]

overview_image:
  src: "/images/projects/TheNorthPoleEscape_Art-1024x571.webp"
  caption: "Outside the log cabin"

key_facts:
  - label: "Who it's for"
    value: "Families playing together at Christmas, on one screen"
  - label: "Our role"
    value: "Game and puzzle design, concept art, Unity development"
  - label: "Platform"
    value: "Unity WebGL, in the browser"
  - label: "Scope"
    value: "9 rooms plus tutorials"
  - label: "Lasting result"
    value: "Reusable Unity extensions for future escape-room games"
---

![Illustrated living room from The North Pole Escape, with an advent calendar, snow globes on the mantel and a Christmas tree.](/images/projects/living-room-1-1-768x430.png "The living room")

{{% carousel title="Designing the rooms and puzzles" %}}
![Hand-drawn kitchen design sketch annotated with puzzle notes, such as where to put ingredients and find a key.](/images/projects/kitchen-768x356.png "Kitchen")
![Concept sketch of the elves' workshop with toy machines, annotated with puzzles like making the candy cane key.](/images/projects/Workshop-768x322.png "Workshop")
![Storyboard sketches of the sleigh puzzle with missing items in red, and the final scene of Santa flying over rooftops.](/images/projects/santas-sleigh-768x689.png "Santa's sleigh")
{{% /carousel %}}

![Unity 2021.3 editor with the living room scene open for a WebGL build, alongside the game's other room scenes.](/images/projects/unity--r4ry4uzksfupz3ozhsvp3wuzhfc69ew0c0vubi1hcq.png "Building the rooms in Unity")

<!-- writeup -->

## The brief

We wanted an escape-room game that a whole family could play together at Christmas, gathered round a single screen. It was inspired by a series of old Flash escape-room games, which can no longer be played since Flash was deprecated; a [video of one of them](https://www.youtube.com/watch?v=f9aL8elugoM) still exists.

We also wanted more than one game out of the work. The project was a chance to build tools in Unity that would let us design and release further escape-room games quickly.

## What we built

The North Pole Escape is a story told through rooms. Players start outside a log cabin and have to find a way through the door. Inside, they search for clues and solve puzzles to unlock more rooms and get everything ready for Christmas Eve. The game has 9 rooms plus tutorials, including:

- **The living room**, with an advent calendar, snow globes and a Christmas tree to search.
- **The kitchen**, where players work out where the ingredients go and find a key.
- **The elves' workshop**, where toy machines are used to make a candy cane key.
- **Santa's sleigh**: players attach the reindeer's reins and give a reindeer a carrot. After take-off, the final puzzle is to deliver the right presents to each house, using clues at every house.

## Designing an art-heavy game

This is an art-heavy game: every clue has to be drawn into the scene. We sketched each room early, with notes on what every object would do and how its puzzle would work, before any final art was made. The sketches above show that stage, from the kitchen notes to the storyboard for the sleigh, where missing items are marked in red.

## Built to be reused

We used Unity to prepare the art and to prototype and design each scene quickly. Unity has some ready-made drag-and-drop features, but most of the game logic is our own C# code. We focused on building extensions on top of Unity, so the next escape-room game can reuse the same room, clue and puzzle systems instead of starting again.

## Technology

| Part | Technology |
|---|---|
| Engine | Unity 2021.3 |
| Code | C#, with our own Unity extensions for escape-room games |
| Platform | WebGL, in the browser |
| Art | Hand-drawn concept sketches and illustrated rooms |

## Questions

**How do families play The North Pole Escape?**
Together, on one screen, working through the rooms as a team to solve each puzzle.

**What did Unusual Technologies get out of building it?**
A reusable set of Unity tools for escape-room games, so new games of this kind can be made much faster.

**Can Unusual Technologies make casual and family games?**
Yes. We design puzzles, art and interaction for players of all ages. See also [Synergy](/projects/synergy/), a single-screen puzzle game.
