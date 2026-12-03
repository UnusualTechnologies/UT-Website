---
title: "Lovemore"
type: "projects"
status: live
project_type: "Client"
tags:
  - "game"
  - "port"
  - "web"
prominence: 22
featured_image: "/images/projects/lovemore.webp"
banner_image: "/images/projects/banners/lovemore.webp"

overview: "For The Victorians Investment Company, makers of the Simgirls series, we ported Lovemore, a relationship role-playing game, from the deprecated Adobe Flash to Adobe AIR, so it runs as a standalone executable and is available on itch.io, with new payments and analytics and long-standing bugs fixed."

try_it:
  links:
    - label: "Play it on itch.io"
      url: "https://simgirls.itch.io/lovemore"

technologies: ["Adobe Flash", "Adobe AIR", "ActionScript", "Game Porting", "Analytics"]

overview_video_id: "GgRT3KiTTsE"

client:
  name: "The Victorians Investment Company (Simgirls)"
  website: "https://simgirls.itch.io/"

key_facts:
  - label: "Who it's for"
    value: "The creator of Simgirls and Lovemore, and the game's players"
  - label: "Our role"
    value: "Platform advice, porting, payments and analytics, bug fixing"
  - label: "Platform"
    value: "From Adobe Flash to Adobe AIR, as a standalone executable"
  - label: "Released on"
    value: "itch.io"
  - label: "The game"
    value: "Single-player relationship RPG with an eight-location world map"
---

{{% carousel title="The game" %}}
![Lovemore dialogue scene: an anime-style character greets a hooded woman with a speech bubble asking if she is 'Little Miss S'.](/images/projects/hvpBHG.jpg "Building relationships through dialogue")
![Lovemore's night-time world map of an island city with locations such as Casino, Airport, Pier and Lovemore Mansion.](/images/projects/1A7_k_.jpg "The world map")
![Lovemore character profile screen showing mood, relationship, honour, love, intelligence and self-image stats.](/images/projects/maw3Ke.jpg "Character stats")
{{% /carousel %}}

<div class="gallery gallery-2col">

![Lovemore trailer title card reading "Rated one of the best dating sims of all time".](/images/projects/Screenshot-2023-01-13-at-16.28.57-min.png "From the trailer")

![Lovemore trailer still of a bearded man in a peaked cap standing in front of rows of uniformed soldiers.](/images/projects/Screenshot-2023-01-13-at-16.29.09-min.png)

</div>

<!-- writeup -->

## The challenge

Lovemore is a single-player role-playing game about building relationships, from the creator of the dating sim Simgirls. Its trailer bills it as "rated one of the best dating sims of all time". Players move around an island city with eight locations, including the Casino, Airport, Pier and Lovemore Mansion, and build up stats such as mood, honour, love, intelligence and self-image.

The game had launched successfully, with few bugs and many hours of play, and its original developers had long since moved on. Then Adobe announced that Flash, the technology the game was built on, would be deprecated over security concerns. Without a port, the game faced becoming unplayable. The client also wanted it exported as an executable so it could be sold on platforms such as Steam and itch.io.

## What we did

- **Chose the new platform with the client.** We looked at the options against the budget and the game's needs, and agreed on Adobe AIR.
- **Ported the game to Adobe AIR.** AIR is part of the Adobe family but is more secure and robust for games. It uses ActionScript, Flash's scripting language, and the Flash rendering engine, so the game moved across with small changes and no loss of gameplay.
- **Replaced payments and analytics.** The servers that handled the game's online payments and player analytics had also been shut down. We reworked the monetisation and set up new payment and analytics systems.
- **Fixed old bugs.** While we were in the code, we fixed bugs the client had lived with since launch.

## Technology

| Part | Technology |
|---|---|
| Original game | Adobe Flash, ActionScript |
| New platform | Adobe AIR, standalone executable |
| Distribution | itch.io |
| Services | New payment and analytics set-up |

## Questions

**Why port to Adobe AIR rather than rebuild?**
AIR runs ActionScript on the Flash rendering engine, so a Flash game can move across with small changes. We chose it with the client to fit the budget and the game's needs.

**Where can I play Lovemore?**
On [itch.io](https://simgirls.itch.io/lovemore).

**Can Unusual Technologies take over software another team built?**
Yes. We pick up existing code, port it or fix it, and keep it running. See also the [RAF Museum Debate Table](/projects/raf-museum/), where we fixed a table that had crashed for years.
