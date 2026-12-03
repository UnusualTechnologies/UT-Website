---
title: "Aquamarina"
type: "projects"
status: live
project_type: "Prototype"
tags:
  - "game"
  - "unity"
  - "vfx"
prominence: 25
featured_image: "/images/projects/aquamarina.png"
banner_image: "/images/projects/banners/aquamarina.png"

overview: "As an in-house R&D project, we built Aquamarina, an underwater game demo in Unity that uses custom shaders for water distortion, fog, caustics and god-rays, and a Boids simulation for shoals of fish, to show realistic visual effects without heavy techniques such as ray-tracing."

technologies: ["Unity", "C#", "ShaderLab", "Shaders", "Boids", "VFX"]

key_facts:
  - label: "Who it's for"
    value: "Players exploring an underwater scene; a showcase of our shader work"
  - label: "Our role"
    value: "In-house design and development: shaders, fish simulation, gameplay"
  - label: "Platform"
    value: "Unity, first-person"
  - label: "Effects"
    value: "Depth distortion, fog, caustics, water surface, god-rays, swimming animation"
  - label: "Gameplay"
    value: "Photo mode, fish bait and 5 hidden collectables"
---

![Finished Aquamarina scene with seaweed, rocks, a sunken boat and a fish shoal, plus controls and a 0/5 pickups counter.](/images/projects/finished1-768x432.png "The finished scene")

{{% carousel title="Building the underwater scene" %}}
![Early Aquamarina test scene: blocks and rocks on rippled sand, with blue fog fading the distance to suggest murky water.](/images/projects/week1-768x361.png "Depth distortion and fog")
![Animated caustic light patterns rippling across the sandy seabed and blocks in the Aquamarina Unity demo.](/images/projects/week3-2.png "Caustics on the seabed")
![View looking up from underwater at a sailboat hull through the distorted, light-scattering water surface.](/images/projects/week3-1.png "The water surface from below")
![Boids-driven shoal of fish swimming above the seabed, with on-screen movement controls for exploring underwater.](/images/projects/week4-768x410.png "A Boids shoal of fish")
![Unity ShaderLab code for Aquamarina's water shader, using camera depth and scrolling noise to offset screen pixels.](/images/projects/shader-768x462.png "Code from the water shader")
{{% /carousel %}}

<!-- writeup -->

## The brief

Aquamarina was a demo to explore how shaders can make a game look realistic. The aim was a small underwater world that feels real, from the distortion and murk of the water to the light on the seabed and the way fish swim. The game itself stayed simple: a few mechanics lead the player to look around and interact with the scene. We built it in Unity with C# and Unity's ShaderLab shader language.

## Looking like water

- **Depth distortion.** The first shader was a post-processing effect that warps the screen more the further away something is. It reads the camera's depth texture and scrolls several kinds of 2D noise across the screen, so the distortion moves.
- **Fog.** A fog shader fades the distance to a constant blue, for the murkiness of real water.
- **Caustics.** These are the rippling light patterns that sunlight makes through moving water. Rather than ray-tracing the light's reflection and refraction, we used repeating animated textures and light cookies. They follow the sun light's intensity and direction, and anything in the sun's shadow gets no caustics.
- **The surface.** Seen from below, the surface uses the same scrolling-noise distortion on the light coming through. The player can't pass it, so only the underside had to look right. A sailboat sets the scene.
- **God-rays.** The beams of scattered sunlight are particles, not volumetric rendering, which was enough for a convincing effect.

## Bringing it to life

The fish use Boids, Craig Reynolds' 1986 simulation of flocking, which follows three rules:

1. **Separation:** move away from neighbours that are too close.
2. **Alignment:** match your neighbours' velocity.
3. **Cohesion:** move towards your neighbours' centre of mass.

Together these make natural-looking shoals. A vertex shader offsets each fish's mesh with a sine wave to animate the swimming. A shark uses the same logic, and the seabed is filled with seaweed, rocks and boats.

## Things to do

The player explores in first person and looks for 5 hidden collectables. A camera takes photos that are saved to the player's computer, with controls for exposure, focal point, tint and temperature. Fish bait draws the shoals to one spot, so the player can see them up close and photograph them.

## Technology

| Part | Technology |
|---|---|
| Engine | Unity, C# |
| Shaders | Unity ShaderLab: post-processing distortion, fog, water surface, vertex animation |
| Lighting | Animated textures and light cookies for caustics; particles for god-rays |
| Fish | Boids flocking simulation |

## Questions

**What are caustics?**
The moving patterns of light on surfaces under or near water, made by sunlight passing through the rippling surface.

**Why not use ray-tracing for the light?**
Ray-tracing is physically accurate but costly. Animated textures, light cookies and particles gave a convincing look without that computing cost.

**Can Unusual Technologies create realistic visual effects for games?**
Yes. We write custom shaders and effects in Unity and other engines. See also our [real-time 3D and visual effects](/services/real-time-3d-and-digital-twins/) work.
