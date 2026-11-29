---
title: Blaze The Maze
type: projects
status: live
project_type: In-house
tags:
  - game
  - steam
prominence: 10
featured_image: /images/projects/BlazeTheMazeIcon.png
banner_image: /images/projects/libraryhero_sm_english.png
overview: >-
  As an in-house project, we built Blaze The Maze, a high-speed multiplayer maze race released on
  the web (itch.io) and Steam, where up to 8 players race through generated mazes on one computer,
  online, or both at once, using controllers, a shared keyboard, a mouse or a touch screen.
overview_video_id: bw9onAxY66U
technologies:
  - JavaScript
  - HTML5 Canvas
  - Colyseus
  - Node.js
  - TypeScript
  - WebSockets
  - Electron
key_facts:
  - label: Who it's for
    value: Players on the web and Steam
  - label: Our role
    value: In-house game design, development, game servers and analytics
  - label: Platforms
    value: HTML5 on itch.io; Electron build on Steam
  - label: Players
    value: Up to 8 on one computer, online, or a mix of both
  - label: History
    value: Rebuilt from Flash through XNA and Unity to a custom web stack; neon theme from 2026
try_it: null
overview_image:
  src: /images/projects/libraryheader_sm_english.png
  caption: ''
client: null
testimonial: null
---

<!-- writeup -->

## The game

Blaze The Maze is a top-down maze race made of short, fast rounds where every split-second decision counts. The first player to reach the goal at the centre of the maze wins the round, and the first to win three rounds wins the match.

Each room can be set up differently: the width and height of the maze, whether players collide with each other, whether orbs are restricted to the leader, and how many of each power-up are in play, such as the Warp Wheel.

## Play it your way

The game is built for flexible multiplayer:

- **Local:** up to 8 players on a single computer, sharing the keyboard and game controllers.
- **Online:** players join rooms on our game servers.
- **Hybrid:** a group on one computer can race against players online.

It works with game controllers, a shared keyboard, mouse steering and touch screens on mobile.

## A long road to release

Blaze The Maze started as a childhood obsession with the Maze Race mini-game in *24 Games* for Windows 95, and has been 14 years in development. It moved from Adobe Flash to XNA and Unity before settling on its current custom web stack.

The theme changed too. Early prototypes tried satirical ideas, including caricatures of world leaders (among them Obama and Putin) and a dinosaur version, before the team settled on the neon look of Blaze The Maze in 2026.

## Servers and analytics

Mazes are raced in real time over WebSockets, with a Colyseus game server (Node.js and TypeScript) hosted on Colyseus Cloud. The browser game is written in plain JavaScript and HTML5 Canvas, and the Steam version packages it with Electron.

All gameplay analytics are sent from the game server, never from the player's browser, to our own analytics system. Live builds and the staging build are tracked separately, and local development sends nothing.

## Technology

| Part | Technology |
|---|---|
| Game client | JavaScript, HTML5 Canvas |
| Multiplayer | Colyseus game server (Node.js, TypeScript), WebSockets, Colyseus Cloud |
| Desktop release | Electron, on Steam |
| Web release | HTML5, on itch.io |
| Analytics | Server-side events to our own analytics system |

## Questions

**How many people can play at once?**
Up to 8 on a single computer. Online play and a mix of local and online players are also supported.

**Where can I play it?**
In the browser on itch.io, or as a download on Steam.

**Can Unusual Technologies build games?**
Yes. We design and build games, and for Blaze The Maze we also run the servers and analyse how it is played. See also [Mere Mortals](/projects/mere-mortals/).
