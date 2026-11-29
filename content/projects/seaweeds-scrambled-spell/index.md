---
title: "Seaweeds' Scrambled Spell"
type: "projects"
status: live
project_type: "Client"
tags:
  - "android"
  - "ar"
  - "game"
  - "ios"
  - "unity"
  - "webgl"
prominence: 32
featured_image: "/images/projects/seaweeds.png"
banner_image: "/images/projects/banners/seeweeds-scrambled-spell.png"

overview: "With the agency Business Creative, we made Seaweeds' Scrambled Spell, a Halloween augmented-reality trail for children at Haven holiday parks that runs straight from the phone's web browser with nothing to download: families scan posters around the park to play minigames and collect the letters of a scrambled spell."

overview_video_id: "uYKctmvKTFE"

technologies: ["Web AR", "Unity WebGL", "OpenCV", "Mobile browsers", "Microphone", "Cloudflare"]

try_it:
  links:
    - label: "Play it now"
      url: "https://web-apps.unusualtechnologies.com/haven-halloween/index.html"
    - label: "Download the AR markers"
      url: "/downloads/Seaweeds-AR-Markers.pdf"

client:
  name: "Business Creative"

key_facts:
  - label: "Where"
    value: "Haven holiday parks, Halloween season"
  - label: "Who it's for"
    value: "Young children and their families"
  - label: "Our role"
    value: "Game design, minigames, web AR development, image tracking, performance tuning"
  - label: "Platform"
    value: "Any modern smartphone browser, no app install"
  - label: "Gameplay"
    value: "Scan posters, play 3 kinds of minigame, collect 5 letters"
---

{{% carousel title="The trail" %}}
![Seaweeds' Scrambled Spell letter screen with one of five letters collected and a prompt to talk like a witch to the next checkpoint.](/images/projects/Movie_006-frame-at-0m25s.jpg)
![Cobweb-clearing minigame: a spooky beach scene covered in spider webs for players to wipe away on their phone.](/images/projects/Movie_003-frame-at-0m2s.jpg)
![Bug-squashing minigame set in a slime-covered room, with a fuzzy purple bug, a splat mark and a progress bar.](/images/projects/Movie_005-frame-at-0m6s.jpg)
![Riddle minigame in a witch's caravan full of Halloween objects, with a rhyming clue about a witch's hat, question 1 of 3.](/images/projects/Movie_006-frame-at-0m8s.jpg)
!["Spell Done!" end screen beneath the Seaweeds' Scrambled Spell logo, shown when the Halloween trail is completed.](/images/projects/Movie_006-frame-at-0m16s.jpg)
{{% /carousel %}}

<!-- writeup -->

## The challenge

Families on holiday want to start an activity now, not after downloading an app over patchy park Wi-Fi onto a phone that's already full. Every download step loses people, and with AR the drop-off can end an activity before it starts.

Business Creative asked us for a Halloween trail for Haven's holiday parks that young children would love, adults would happily join in with, and anyone could start in seconds.

## What we built

A trail of posters around the park. Scanning a poster with the phone's browser opens a short minigame:

- **wipe away cobwebs** to reveal a spooky scene;
- **squash bugs** in a slime-covered room;
- **solve riddles** in a witch's caravan, three at a time.

Each game wins a letter. Some steps use the microphone: one asks players to talk like a witch on the way to the next poster, another to scream when a ghost appears. Five letters unscramble the spell, and the trail ends with "Spell Done!".

## Designing for families

- **Short and replayable**, so every child in a group gets a turn without a queue.
- **Impossible to fail.** It rewards taking part, not skill, so the youngest players finish too.
- **Few words, clear instructions**, because people are standing outside, often with small children, in the weather.
- **The park is the game.** The minigames are short breaks on a walk around the real park, not a reason to stare at a phone.

## Making AR work in a browser

Web AR removes the download, but browsers can't do many things native apps take for granted. The fixes we built:

- **Microphone.** Unity can't use the microphone in a web build, so we handled audio in the browser and built a bridge to pass it into the game. The same change fixed a video sync problem.
- **Rear camera.** Phones opened the front "selfie" camera and wouldn't list the others until the page reloaded. We hid a forced reload behind a loading screen, so players never see it.
- **Image tracking.** With no native AR library available, we used OpenCV to recognise the posters, designed marker backgrounds with extra detail for it to lock onto, and added an on-screen crosshair showing where to point.
- **Loading time.** We tuned compression, used MP4 video instead of sprite sheets, and cached the build with Cloudflare, so it loads quickly on mobile data and even faster at the next poster.
- **Transparent video.** Browsers need particular formats for see-through video (WebM with VP8, or Apple ProRes 4444), so we added that step to the art pipeline.

## Technology

| Part | Technology |
|---|---|
| Game | Unity, WebGL build |
| AR | OpenCV image tracking, custom poster markers |
| Device access | Browser-to-Unity bridges for microphone and camera |
| Delivery | Cloudflare caching, compressed assets, MP4 and WebM video |

## Questions

**Do visitors need to download an app?**
No. Seaweeds' Scrambled Spell runs in the phone's web browser. Scanning a poster is enough to start.

**Can I try it?**
Yes. Use the "Play it now" link and the downloadable AR markers above.

**Can Unusual Technologies build trails for visitor attractions?**
Yes. We have made AR trails for holiday parks and nature trails, and installations for museums and visitor attractions. See also [Friendly Fox Adventures](/projects/friendly-fox-adventures/).
