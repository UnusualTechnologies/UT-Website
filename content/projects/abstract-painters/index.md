---
title: "Moving Sound Pictures: The Abstract Painters"
type: "projects"
status: live
project_type: "Client"
tags:
  - "art"
  - "immersive"
  - "science-and-research"
  - "unreal-engine"
  - "vr"
prominence: 52
featured_image: "/images/projects/abstract-painters.webp"
banner_image: "/images/projects/banners/abstract-painters.webp"

overview: "For a Hamburg University of Music and Theatre (HfMT) research project led by Dr Konstantina Orlandatou on painting with sound, we took over a buggy student-built VR prototype in Unreal Engine and turned it into a stable VR artwork that talks to external sound systems over Open Sound Control (OSC), so the university could meet its research goals."

technologies: ["Unreal Engine", "C++", "Blueprints", "VR", "HTC Vive Pro", "OSC", "Pure Data", "MIDI"]

client:
  name: "Hamburg University of Music and Theatre (HfMT)"
  logo: "/images/projects/HFMT_Logo-300x300.webp"

overview_video_id: "y_7zK5KtHg0"

key_facts:
  - label: "Who it's for"
    value: "Music and theatre researchers exploring painting with sound, and the visitors who use the VR artwork"
  - label: "Our role"
    value: "Took over a student prototype: bug fixing, Blueprint-to-C++ rework, OSC networking"
  - label: "Platform"
    value: "Unreal Engine VR on HTC Vive Pro"
  - label: "Sound"
    value: "OSC link to external sound systems, with MIDI and Pure Data"
  - label: "Date"
    value: "Work dated March 2019"

testimonial:
  video_id: "f0WeDa1nXAY"
---

![Inside the Moving Sound Pictures VR experience: robotic virtual hands shaping a yellow semicircle and red grid in a painted space.](/images/projects/part2_0-768x480.jpg "Painting with sound inside the VR artwork")

<div class="gallery gallery-2col">

![A visitor wearing an HTC Vive Pro headset and holding its controllers in front of a framed abstract painting.](/images/projects/SH_1819_klein-768x512.jpg "A visitor in the HTC Vive Pro headset")

![HTC Vive Pro VR kit: headset, two base stations and two motion controllers.](/images/projects/full-kit.webp "The HTC Vive Pro kit")

</div>

<div class="gallery gallery-2col">

![Unreal Engine Blueprint event graph for a grabbable object, with variables for sound on grasp, Z level and gravity on height.](/images/projects/BlueprintGrasp-768x432.webp "A grabbable object in Unreal Engine Blueprints")

![Show-control software patch for the project, with nodes for sounds, modulation, video, MIDI and Pure Data integration.](/images/projects/score-768x432.png "OSC integration with sound, MIDI and Pure Data")

</div>

<!-- writeup -->

## The brief

Researchers at the Hamburg University of Music and Theatre (HfMT), led by Dr Konstantina Orlandatou, were exploring the idea of painting with sound: a visitor in virtual reality (VR) shapes an abstract painting, and the shapes they handle make sound.

Students had built a first version in Unreal Engine using Blueprints, the engine's visual scripting system. It was basic and had bugs. The university needed it to become a stable program that could connect to the sound systems used in the research, so that the project could meet its wider research goals.

## What we built

- **A stable VR experience.** We adopted the students' project, fixed the bugs in their Blueprints and made the program robust.
- **Objects you paint with.** In VR, the visitor uses virtual hands to grab and move shapes in a painted space. Each grabbable object has its own settings, such as the sound it plays when grasped and how gravity acts on it at different heights.
- **A network link to sound systems.** We added Open Sound Control (OSC), a protocol for sending live control data between music software and hardware, so the VR program can drive external sound systems as the visitor works.
- **VR hardware.** The experience runs on an HTC Vive Pro headset, with two base stations and two motion controllers.

## From Blueprints to C++

Blueprints are quick for simple logic, but the experience we wanted to build needed more complex logic and design patterns than they could handle well. We moved that logic into native C++ inside Unreal Engine.

This let us customise the program to the research, rather than being limited by what the student prototype's tools could express.

## Sound over the network

With OSC in place, the VR program became one part of a larger sound set-up. In the show-control patch used with the project, OSC messages from VR sit alongside sounds, modulation, video, MIDI and Pure Data, an open-source visual programming language for audio. Unreal Engine's own audio plays sound inside the experience, and the external systems receive the same events over the network.

## Technology

| Part | Technology |
|---|---|
| Engine | Unreal Engine (Blueprints and C++) |
| Headset | HTC Vive Pro, with two base stations and two controllers |
| Networking | Open Sound Control (OSC) |
| Sound | Unreal Engine audio, external sound systems, MIDI, Pure Data |

## Questions

**What is Open Sound Control (OSC)?**
A protocol for sending live control messages over a network between music software, instruments and other programs. Here it lets the VR program trigger and shape sound on external systems.

**Why move from Blueprints to C++?**
The experience needed more complex logic and design patterns than Blueprints could support well. C++ gave us that control inside the same Unreal Engine project.

**Can Unusual Technologies work with university researchers?**
Yes. We take on research prototypes, make them reliable and build what the research needs next. See also [Co-Play](/projects/co-play/), built with researchers at the University of Sussex.
