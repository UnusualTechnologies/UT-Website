---
title: "AR Business Card"
type: "projects"
status: live
project_type: "In-house"
tags:
  - "ar"
  - "publicity-stunt"
  - "web"
prominence: 12
featured_image: "/images/projects/ar-business-card.png"
banner_image: "/images/projects/banners/augmented-reality-business-card.webp"

overview: "As an in-house project, we built an augmented reality business card in Lens Studio that opens in the phone's browser, plays chroma-keyed videos of presenters introducing our games, training and installation work, and ends with a scratch card offering a free consultation, so people we meet at events see what we do instead of just reading it."

try_it:
  links:
    - label: "Try It"
      url: "https://web-apps.unusualtechnologies.com/ar-business-card/index.html"

technologies: ["AR", "Lens Studio", "HTML", "JS", "CSS", "Model Viewer", "Chroma key"]

overview_video_id: "Y6GEYAIv9Ak"

key_facts:
  - label: "Who it's for"
    value: "Potential clients we meet at events"
  - label: "Our role"
    value: "In-house: UX wireframes, AR development, filming and editing"
  - label: "Platform"
    value: "Web AR on mobile, built in Lens Studio"
  - label: "Prototypes"
    value: "AR.js, WebXR and Model Viewer before Lens Studio"
  - label: "Features"
    value: "Three video categories, services scratch card, QR code to share"
---

{{% carousel title="The finished business card" %}}
![AR business card start screen with a light bulb drawing and the prompt "Pull the cord to start".](/images/projects/Screenshot_20241017-120217-768x1707.png "Pull the cord to start")
![Chroma-keyed presenter standing in a garden in AR, beside a "Training & Education" label and a "Look around!" prompt.](/images/projects/Screenshot_20241017-150844-768x1707.png "A presenter in AR")
![Unscratched services scratch card screen with three "Scratch me!" panels.](/images/projects/Screenshot_20241017-120303-768x1707.png "The services scratch card")
![Scratch card screen revealing Unusual Technologies' services and a prize to arrange a free consultation.](/images/projects/Screenshot_20241017-120330-768x1707.png "The prize: a free consultation")
![Share screen with a QR code so the AR business card can be passed on to someone else.](/images/projects/Screenshot_20241017-120413-768x1707.png "Share it with a QR code")
![Lens Studio script that downloads a remote prefab asset and spawns it once it has loaded.](/images/projects/Screenshot-2024-10-23-160513-e1729695961100.png "Loading remote assets in Lens Studio")
{{% /carousel %}}

{{% carousel title="Early Model Viewer prototype" %}}
![Early Model Viewer prototype placing a 3D scanned figure on a desk in AR, with a link to see Unusual Technologies' projects.](/images/projects/Screenshot-8-Apr-2024-11_25_21-768x1707.png)
![Early AR prototype showing a wireframe cartoon robot holding a gem on a glowing hexagonal platform in a living room.](/images/projects/WhatsApp-Image-2023-07-14-at-2.50.35-PM-1.jpeg)
![HTML code for the Model Viewer prototype, with a model-viewer element, an Activate AR Mode button and a fallback QR code.](/images/projects/Screenshot-2024-10-23-150103-e1729692320229.png)
![Model Viewer prototype web page with a 3D scanned figure, an Activate AR Mode button and a Contact Us button.](/images/projects/Screenshot-23-Oct-2024-15_00_00-768x1707.png)
{{% /carousel %}}

<div class="gallery gallery-2col">

![Wireframe flow for the AR business card, from permissions and start screen to video categories, sharing and the scratch card.](/images/projects/Untitled-2024-10-17-1159-768x582.png "Planning and wireframing the design")

![Lens Studio editor with three presenter videos labelled Games, Training & Education and Installations & Attractions in the scene.](/images/projects/Screenshot-2024-10-23-152516-1024x535.png "Developing in Lens Studio")

</div>

<div class="gallery gallery-2col">

![Video frame of a presenter filmed against a green screen before chroma keying.](/images/projects/EducationTest-frame-at-0m10s.jpg "Before...")

![Green-screen presenter frame with added Unity, Unreal and Godot logos, programming language icons and game examples.](/images/projects/WithImageTest-frame-at-0m9s.jpg "After!")

</div>

{{< youtube PEQQ-FxnRvM >}}

<!-- writeup -->

## The brief

We do a wide range of work, and that is hard to explain on a paper business card. As a software company, we wanted a card that would show people what we do, and be an example of our work in itself.

It had to be memorable, show quickly what we do, and give people a way to start working with us.

## What we built

The card opens an augmented reality (AR) experience in the phone's browser.

- **A playful start.** The first screen asks the user to pull a light-bulb cord to begin.
- **Presenters in your room.** Presenters, filmed on green screen and chroma-keyed, appear in AR around the user. There are three categories: Games, Training & Education, and Installations & Attractions. Edited graphics, such as engine logos (Unity, Unreal, Godot), programming languages and game examples, appear beside them.
- **A scratch card.** Three "Scratch me!" panels reveal our services and a prize: a link to arrange a free consultation.
- **Easy to pass on.** A QR code screen lets one person share the card with the next.
- **Assets loaded on demand.** A Lens Studio script downloads content from a remote server and spawns it once it has loaded.

## Finding the right AR technology

The card went through several versions as we tested web AR technologies.

- **AR.js and WebXR** were the first prototypes. Each had limits, from needing printed markers for tracking to patchy browser support and features.
- **Model Viewer** powered the first public prototype: a 3D scanned figure placed on a desk in AR, with animation, audio, an "Activate AR Mode" button and a fallback QR code. It was simple, but gave us too little control over the look and feel.
- **Lens Studio** was chosen after more iterations and testing. It allowed more interaction and gamification, which make the message more memorable.

We planned the flow in wireframes, from permissions and the start screen to the video categories, sharing and the scratch card, before building it.

## Filming the content

We first tried 3D models, then switched to video. We filmed a series of short presenter videos against a green screen, then chroma-keyed and edited them with graphics showing the range of our work. The behind-the-scenes video above shows how they were made.

## Technology

| Part | Technology |
|---|---|
| Final AR experience | Lens Studio, web AR |
| Prototypes | AR.js, WebXR, Model Viewer |
| Web pages | HTML, JavaScript, CSS |
| Video | Green-screen filming, chroma keying, editing |

## Questions

**Do people need to install an app?**
No. The card opens in the phone's web browser.

**Why video instead of 3D models?**
Our 3D-model prototype in Model Viewer didn't give the look and feel we wanted. Filmed presenters, chroma-keyed into AR, let us show the full range of our work.

**Can Unusual Technologies build AR experiences for marketing?**
Yes. We have also built web AR for a visitor attraction trail. See also [Seaweeds' Scrambled Spell](/projects/seaweeds-scrambled-spell/).
