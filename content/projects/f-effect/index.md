---
title: "F-Effect"
type: "projects"
status: live
project_type: "Client"
tags:
  - "360-video"
  - "art"
  - "immersive"
  - "music"
  - "unity"
  - "vr"
prominence: 38
featured_image: "/images/projects/f-effect.webp"
banner_image: "/images/projects/banners/f-effect.webp"

overview: "For F-Effect, we turned the brand's psychedelic relaxation videos into a 360-degree VR app with five experiences, built as a low-cost prototype to test the business model and how people respond to the experience in VR, with an in-app questionnaire to collect their feedback."

technologies: ["VR", "360 Video", "Video Editing", "Custom Shaders", "Vimeo API", "Google Sheets"]

client:
  name: "F-Effect"
  website: "https://f-effect.com/"

overview_video_id: "0D2-DVrCyUU"

key_facts:
  - label: "Who it's for"
    value: "F-Effect, a brand of harmonisation and relaxation videos, and its users"
  - label: "Our role"
    value: "360 video conversion, VR app development, shaders, feedback questionnaire"
  - label: "Purpose"
    value: "Prototype to test the business model and the experience in VR"
  - label: "Experiences"
    value: "New Dawn, Zen, Harmony, Relief, Resolve"
  - label: "Aim"
    value: "Each experience aims to bring euphoria within 15 minutes"
---

{{% carousel title="The five experiences" %}}
![F-Effect's New Dawn experience tile, labelled Energy, with a psychedelic purple video thumbnail in a dotted frame.](/images/projects/Screenshot-2023-02-13-at-14.43.19-min-300x269.png "New Dawn - Energy")
![F-Effect's Zen experience tile, labelled Detox / Love, with an orange-and-green psychedelic video thumbnail.](/images/projects/Screenshot-2023-02-13-at-14.43.44-min-300x270.png "Zen - Detox / Love")
![F-Effect's Harmony experience tile, labelled Communication, with an iridescent video thumbnail in a dotted star frame.](/images/projects/Screenshot-2023-02-13-at-14.43.05-min-300x270.png "Harmony - Communication")
![F-Effect's Relief experience tile, labelled Relaxation / Pain Relief, with a green-and-gold kaleidoscope thumbnail.](/images/projects/Screenshot-2023-02-13-at-14.42.51-min-300x270.png "Relief - Relaxation / Pain Relief")
![F-Effect's Resolve experience tile, labelled Productivity, with a red kaleidoscopic thumbnail in a dotted star frame.](/images/projects/Screenshot_29-300x300.png "Resolve - Productivity")
{{% /carousel %}}

<!-- writeup -->

## The brief

F-Effect makes psychedelic videos for harmonisation and relaxation. Each experience aims to bring people to a state of euphoria within 15 minutes. The client's hypothesis was that the immersion of virtual reality would make the experiences more effective, so they asked us to move the brand into a 360-degree VR experience.

It was a prototype with two questions to answer: is the business model feasible, and how do people respond to the experiences in VR? The client didn't want to commit too many resources before knowing whether it was worth further investment, so the build had to stay lean.

## What we built

A VR app offering five experiences, each with its own purpose:

- **New Dawn:** energy
- **Zen:** detox and love
- **Harmony:** communication
- **Relief:** relaxation and pain relief
- **Resolve:** productivity

The videos are hosted on Vimeo. When a user chooses to download one, the app requests it through the Vimeo API.

## From flat video to 360 VR

The main technical challenge was converting regular video into 360-degree VR. We edited the videos heavily in several art and video packages to produce a continuous 360 video at a reasonable resolution. On top of the video, we layered further assets and custom shaders to give the app its rich, immersive look.

## Feedback on a small budget

Regular contact with the client was essential to make sure the brand came across accurately in VR. The client also needed to hear from users, so we built a questionnaire into the app. To keep costs low, the answers go to a free Google spreadsheet rather than a database.

## Technology

| Part | Technology |
|---|---|
| Platform | VR app |
| Video | 360 conversion in art and video editing software |
| Graphics | Layered assets, custom shaders |
| Hosting | Vimeo, downloaded through the Vimeo API |
| Feedback | In-app questionnaire, Google Sheets |

## Questions

**Why build a prototype rather than the full product?**
The client wanted to test the business model and the VR experience before committing more money.

**How was user feedback collected?**
Through a questionnaire inside the app, with the answers stored in a Google spreadsheet to keep costs low.

**Can Unusual Technologies build VR wellbeing experiences?**
Yes. See also [The Tarot Experience](/projects/the-tarot-experience/), a reflective VR experience we optimised and published on the Meta Quest and Steam stores.
