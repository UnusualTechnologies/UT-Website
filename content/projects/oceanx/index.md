---
title: "OceanX Digital Twin"
type: "projects"
status: live
project_type: "Client"
tags:
  - "data-visualisation"
  - "science-and-research"
  - "unity"
  - "vfx"
prominence: 100
featured_image: "/images/projects/OXDigitalTwin_Thumb.webp"
banner_image: "/images/projects/OXDigitalTwin_Banner.webp"
aliases:
  - /projects/oceanx-digital-twin/

overview: "For OceanX, the ocean exploration non-profit, we are building the Digital Twin, a realistically rendered globe in Unity that brings OceanX's ocean data into one place, so a scientist, a decision-maker or a student can move from the whole planet down to the seafloor at a single dive site and see every dataset in position; it was shown at OceanX's Singapore summit in 2026."

technologies: ["Unity", "Digital Twin", "Data Visualisation", "GIS data", "VFX", "Laravel", "Video Processing"]

client:
  name: "OceanX"
  logo: "/images/projects/pasted-image-1793013130291.png"
  website: "https://oceanx.org/"

overview_video_id: "rJ2bNdqfXJQ"

key_facts:
  - label: "Who it's for"
    value: "Scientists comparing datasets, decision-makers assessing areas for protection, students seeing ocean data for the first time"
  - label: "Our role"
    value: "Visual design, the Unity globe, the data server and the ROV video pipeline"
  - label: "Data shown"
    value: "Ocean datasets on the globe, seafloor terrain, ROV dive tracks and video, CTD water-column casts, AI species detections"
  - label: "Shown at"
    value: "OceanX Singapore summit 2026 (the Digital Twin); UN Ocean Conference 2025 (our first prototype)"
  - label: "Status"
    value: "Ongoing"
---

<video autoplay loop muted playsinline preload="none" poster="/images/projects/oceanx-digital-twin-2-poster.webp" aria-label="The OceanX Digital Twin's realistically rendered globe turning from South-East Asia to Africa, with dive-site markers.">
  <source data-src="/videos/oceanx-digital-twin-2.mp4" type="video/mp4">
</video>

<div class="gallery gallery-2col">

<video autoplay loop muted playsinline preload="none" poster="/images/projects/oceanx-digital-twin-3-poster.webp" aria-label="The Digital Twin globe overlaid in turn with different colour-mapped ocean datasets across the Atlantic and Indian Oceans.">
  <source data-src="/videos/oceanx-digital-twin-3.mp4" type="video/mp4">
</video>

<video autoplay loop muted playsinline preload="none" poster="/images/projects/oceanx-digital-twin-1-poster.webp" aria-label="Seamount terrain in the OceanX Digital Twin, with a funnel-shaped CTD water-column profile and glowing ROV dive tracks.">
  <source data-src="/videos/oceanx-digital-twin-1.mp4" type="video/mp4">
</video>

<video autoplay loop muted playsinline preload="none" poster="/images/projects/oceanx-digital-twin-5-poster.webp" aria-label="CTD casts rendered as 3D columns over seamount terrain, coloured by measurement, with readouts of depth, temperature and salinity.">
  <source data-src="/videos/oceanx-digital-twin-5.mp4" type="video/mp4">
</video>

<video autoplay loop muted playsinline preload="none" poster="/images/projects/oceanx-digital-twin-4-poster.webp" aria-label="Coral detections along an ROV dive path, with an info card for the bamboo coral Acanella arbuscula giving depth and AI score.">
  <source data-src="/videos/oceanx-digital-twin-4.mp4" type="video/mp4">
</video>

</div>

<video autoplay loop muted playsinline preload="none" poster="/images/projects/oceanx-digital-twin-6-poster.webp" aria-label="The Digital Twin camera following a glowing dive track to the seafloor, where a 3D ROV model projects its camera footprint.">
  <source data-src="/videos/oceanx-digital-twin-6.mp4" type="video/mp4">
</video>

## The first prototype

{{< youtube ipCscTs8UiA >}}

<div class="gallery gallery-2col">

![3D model of the OceanX ROV at 248 m depth, with live temperature, pressure, salinity and oxygen readouts and a sidebar identifying jellyfish species.](/images/projects/oceanxweb-1024x522.webp "Mid-water at 248 m")

![The OceanX ROV near the seabed at 1,000 m; boxes mark species detections and a panel reports 86% species-identification accuracy across 100,000 possible species.](/images/projects/oceanxweb2-1024x509.webp "Species detections at 1,000 m")

</div>

<div class="gallery gallery-2col">

![Labelled 3D model of the OceanX ROV showing its sensors, propulsion thrusters and Schilling grabber arms.](/images/projects/oceanxweb3-1024x864.webp "The ROV, modelled from its blueprints")

![Seamount sonar data as a colour depth map (top) and the same terrain rebuilt as a 3D environment in Unity (bottom).](/images/projects/oceanxweb4.webp "From sonar data to 3D terrain")

</div>

![The OceanX ROV's recorded dive path traced as a white line across 3D seafloor terrain.](/images/projects/oceanxweb5-1024x787.webp "The recorded dive path")

<!-- writeup -->

## The challenge

OceanX, the ocean exploration non-profit, gathers many kinds of data on its missions: maps of the seafloor, the tracks of its ROV (remotely operated vehicle) dives, video from the ROV's cameras, water measurements, and the species its AI identifies in the footage. Each kind usually lives in its own files and its own charts.

OceanX wanted one tool for any kind of ocean data, where everything can be seen in one place at the same time, with clear visuals for what is directly measured and what can be inferred. It had to work for very different people: a scientist comparing datasets, a decision-maker assessing an area for protection, and a student seeing ocean data for the first time.

## What we built

A full-globe visualisation tool in Unity. You start with the whole planet and zoom down to the seafloor at a single dive site, with every dataset rendered accurately in place.

- **The globe** shows OceanX's dive sites, and colour-mapped ocean datasets can be laid over it in turn.
- **At a dive site**, the seafloor terrain is rebuilt in 3D, with the ROV's dive tracks glowing above it.
- **CTD casts**, the instrument profiles that measure the water column from the surface down, stand as 3D columns coloured by measurement, with readouts of depth, temperature, salinity and dissolved oxygen. One cast shown reaches 840 m.
- **Species detections** sit along the dive path. One example is the bamboo coral *Acanella arbuscula*, identified at about 599 m, with its info card showing depth and the AI's score.
- **The ROV** follows its track as a 3D model, projecting its camera footprint onto the seafloor.

The location shown in the footage is Timor-Leste.

## Visuals that make the data readable

The globe is rendered realistically, so the data sits on a recognisable version of our planet rather than in an abstract chart. Measurements keep their real position and depth, so a viewer can see where a reading was taken, how deep, and what lives there, in one view. Building on the underwater lighting and effects we created for the prototype (below), the visual design is what lets the same tool serve a specialist and someone new to ocean science.

The species detections come from an AI that analyses the ROV footage after each dive. The AI belongs to OceanX, and we are building it for them.

## Dive video, frame for frame

An ROV records its dive as a series of video files, roughly 30 minutes each, with gaps between them, sometimes of hours, and the recorders keep running after the vehicle is back on deck. We built a pipeline that places every segment at its true time on the dive's timeline, fills gaps with black, and trims the video to the dive itself, from the first to the last position fix in the navigation file. The result is one continuous clip that plays in the Digital Twin in exact step with the ROV's movement. A small report with each clip shows how much of the dive has footage, so a badly recorded dive stands out.

## Behind the globe

Ocean datasets are large. We built a server that lets the globe load each location's data quickly, without long downloads, and keeps it private to signed-in users. Administrators organise missions and survey areas, and the datasets of seven data types attached to them, in an admin panel. The Unity app signs in, lists the locations and their data, and receives short-lived, secure links to the files. Adding a new type of data is designed to be easy.

## Where it started: the prototype

Our work with OceanX began with a video prototype, made so OceanX had something to show at the United Nations Ocean Conference in 2025 and so we could decide together what to build next. It is a real-time 3D replay of a single ROV dive, built in Unity:

- **The seabed** is rebuilt from sonar topography data, so the terrain matches the real seamount.
- **The ROV** follows its recorded path. We modelled it from OceanX's blueprints and labelled its sensors (altimeter, depth sensors, multibeam sonar, RBR sensor, fluxgate compass, rate gyro and hydrophones), eight electric thrusters, and its Schilling grabber and manipulator arms.
- **Live readouts** show depth, time, temperature, pressure, salinity and oxygen saturation as the dive goes down to about 1,000 m, with mid-water views at 248 m.
- **Species detections** appear along the dive, with a panel showing the AI model's own statistics, such as 86% identification accuracy across about 100,000 possible species, so viewers can judge how far to trust each detection.

The prototype set the visual standard and the way of linking data to position and time that the Digital Twin now applies to the whole globe.

## How we work

We work with OceanX's experts, the people who collect the data, and exchanged data with them throughout to keep every view accurate. Ocean science was new to us when we started. To build the prototype and then the Digital Twin, we learned how sonar bathymetry is captured and processed, how an ROV and its instruments work, and how CTD casts, dive video and species detections are recorded. Learning a complex field from its experts, quickly, is how we work in science, health and industry.

## Technology

| Part | Technology |
|---|---|
| Globe and visualisation | Unity (C#), realistic globe rendering, underwater lighting and visual effects |
| Terrain | Sonar bathymetry processed into 3D terrain |
| Data server | Laravel, admin panel, secure sign-in and short-lived file links |
| ROV video | JavaScript pipeline producing frame-accurate clips for Unity |
| Data | Ocean datasets, seafloor terrain, dive tracks, CTD casts, ROV video, AI species detections |

## Questions

**What is an ocean digital twin?**
A digital copy of the ocean built from real measurements. Here, it is a 3D globe where each of OceanX's datasets is shown where and how deep it was collected.

**What was the first OceanX video?**
A prototype: a 3D replay of a single deep-sea dive, made for the 2025 United Nations Ocean Conference to show what was possible and to shape what OceanX wanted to build with us. The Digital Twin grew from it.

**Who owns the species-detection AI?**
OceanX. We are building the AI for OceanX, and it belongs to them.

**Can Unusual Technologies visualise other scientific data?**
Yes. We turn GIS, sensor and research data into real-time 3D tools for scientists, decision-makers, educators and the public.
