---
title: "LEGO Playtables"
type: "projects"
status: live
project_type: "Client"
tags:
  - "gamification"
  - "installation"
  - "motion-sensor"
  - "projection-mapping"
  - "unity"
prominence: 100
featured_image: "/images/projects/lego-playtables.webp"
banner_image: "/images/projects/banners/lego-playtables.webp"

overview: "Working with a creative technology studio, we wrote the software for projection-mapped LEGO play tables installed in six LEGOLAND Discovery Centres around the world: depth cameras track children's hands, so touching the real LEGO scene sets off animations and sound projected onto it."

technologies: ["Unity", "Projection Mapping", "Depth Sensors", "Hand Tracking", "Audio FX", "3D Mapping"]

client:
  name: "LEGOLAND Discovery Centre"
  logo: "/images/projects/LegoDiscoveryCenter_Logo-300x300.webp"

overview_video_id: "LUEJi22K6Co"
key_facts:
  - label: "Partner"
    value: "A creative technology studio, who designed and built the hardware"
  - label: "Installed"
    value: "Six LEGOLAND Discovery Centres worldwide"
  - label: "Our role"
    value: "All the software: Unity, depth-camera hand tracking, projector calibration, sensor and operating-system R&D"
  - label: "Hardware per table (by our partner studio)"
    value: "PC, two projectors, depth camera, speakers, over 70 kg of LEGO"
  - label: "Themes"
    value: "Underwater, Dinosaur, Arctic"
---

![Top-down view of the dinosaur LEGO Playtable, with projection-mapped lava flowing down a LEGO volcano.](/images/projects/LegoPlaytable_Image_4.webp "Projected lava on the dinosaur table")

<div class="gallery gallery-2col">

![The dinosaur LEGO Playtable modelled in Unity, with its volcano, island scenery and an on-table instruction screen.](/images/projects/LegoPlaytable_Image_2-768x373.webp "The table rebuilt in Unity")

![Entrance to a LEGOLAND Discovery Centre with Chinese and English signage and a LEGO lion sculpture.](/images/projects/LegoPlaytable_Image_3-768x768.webp "One of the Discovery Centre sites")

</div>

<!-- writeup -->

## The brief

A creative technology studio designed and built the tables and their hardware, and asked us to write the software that would bring them to life. Children build at the table with help from digital instructions; above them, a raised box holds the projectors, speakers and a depth camera. Our software had to turn the camera's view of children's hands into touch interactions, and play projected animations and sound that line up exactly with the LEGO underneath.

It was also an R&D project. The Microsoft Kinect, the usual depth camera for this kind of work, was nearing end of life, so the studio wanted to know whether the Zed stereo camera could replace it, and whether Linux would run the installation more reliably than Windows.

## What we built

- **A digital twin of each table in Unity.** We modelled the table accurately, then textured and animated it. Two cameras in the scene look down on the model; after calibration, each becomes the output of one of the two projectors, so the animation lands on the right bricks.
- **Hand tracking.** The depth camera sees children's hands in 3D. We turned those positions into 2D points and mapped them back onto the 3D scene, so a touch on the real table triggers the right animation.
- **Three themes:** Underwater, Dinosaur and Arctic. Projected animals and scenery react to touch, and on the Dinosaur table a timed volcanic eruption pours lava down the LEGO volcano to draw visitors over.
- **All-day reliability.** The tables run unattended through opening hours, so we tested the software for long runs and kept CPU and GPU load low to protect the hardware.

## What the R&D found

**Kinect beat Zed.** The Zed camera worked for tracking, but the Kinect was easier to use and better supported in Unity. The Zed works out depth from two cameras, like human eyes, so changing light and the bright projections on the table confused it. The Kinect projects its own pattern of infrared dots, and was far less affected.

**Windows beat Linux.** At the time, Unity's Linux support wasn't robust enough to build the software to the standard needed, so we moved development and installation to Windows and kept the focus on reliability.

Being able to tell a client which hardware to buy, and why, is part of the job when software and hardware have to work as one.

## Technology

| Part | Technology |
|---|---|
| Engine | Unity |
| Sensing | Depth cameras: Microsoft Kinect (chosen), Zed stereo camera (tested) |
| Output | Two calibrated projectors per table, speakers |
| Operating system | Windows (chosen), Linux (tested) |

## Questions

**What is a projection-mapped play table?**
A physical table, here built from LEGO, with projectors above it that paint animation onto the exact shapes below. Add a depth camera and the projections react when people touch the table.

**Did the tables reach real visitors?**
Yes. The tables were installed at six LEGOLAND Discovery Centres around the world.

**Can Unusual Technologies build installations that combine hardware and software?**
Yes. Here our partner studio built the hardware and we wrote all the software, tested the sensors and calibrated the projectors. On the [RAF Museum Debate Table](/projects/raf-museum/) we replaced the hardware as well as the software.
