---
title: "Popup View"
type: "projects"
status: live
project_type: "Client"
tags:
  - "android"
  - "ar"
  - "art"
  - "ios"
  - "unity"
prominence: 30
featured_image: "/images/projects/popup-view.webp"
banner_image: "/images/projects/banners/popup-view.webp"

overview: "For Visioning Lab, we built the foundations of Popup View, a \"YouTube for augmented reality\": a Unity editor tool that lets creators, including non-developers, publish AR experiences to the cloud, and an iOS and Android app that plays them when triggered by an image, a sound or a location, with no app update needed for new content."

try_it:
  links:
    - label: "Get it on Android"
      url: "https://play.google.com/store/apps/details?id=com.visioninglab.popupview"
    - label: "Get it on Apple"
      url: "https://apps.apple.com/us/app/popupview/id1571958118"

technologies: ["Unity", "AR", "Unity Addressables", "AWS", "iOS", "Android", "3D", "Animation"]

client:
  name: "Visioning Lab"
  website: "https://www.popupview.com/"

overview_video_id: "raK9p4TQvlY"
key_facts:
  - label: "Who it's for"
    value: "AR creators, including non-developers, and the people who discover their work"
  - label: "Our role"
    value: "Unity editor tools, content delivery on AWS, prototype app, training"
  - label: "Platform"
    value: "Unity; iOS and Android"
  - label: "Triggers"
    value: "Images, sound and geolocation"
  - label: "Training"
    value: "Taught a group of university interns to create and publish AR content"
---

<div class="gallery gallery-2col">

![Phone running Popup View over a goldfinch photo, with a low-poly 3D goldfinch appearing above it in AR.](/images/projects/Screenshot-2022-12-21-at-10.20.50-min.png "A 3D goldfinch triggered by a photo")

![Phone held over a printed butterfly image among leaves, triggering an animated AR butterfly in Popup View.](/images/projects/Screenshot-2022-12-21-at-10.20.34-min.png "An animated butterfly triggered by a print")

</div>

{{% carousel title="Campaigns in the app" %}}
![Popup View app showing a winged 3D dragon in AR above its dragon trigger image on a computer screen.](/images/projects/Screenshot_20230712-113225_Popup-View-768x1530.jpg)
![Popup View home screen listing searchable AR campaigns, including Butterfly - Sweet Like Nectar, Bugs in the Woods and Pow! + Love!](/images/projects/Screenshot_20230712-111903_Popup-View-e1689158275344.jpg)
![Campaign page for Butterfly - Sweet Like Nectar, with instructions and six coloured trigger images that launch the AR NFT artwork.](/images/projects/Screenshot_20230712-111914_Popup-View-e1689158288419.jpg)
{{% /carousel %}}

<!-- writeup -->

## The brief

Visioning Lab wanted a platform where creators could upload augmented reality (AR) experiences and the public could search for them, much as YouTube works for video. Two problems had to be solved. Creators, many of them not developers, needed a simple way to publish AR content. And new content had to reach the app without a new release through the app stores every time.

## What we built

- **A Unity editor extension for creators.** Following a few simple instructions, a creator packages their work and uploads it to an AWS server, without writing code.
- **Content delivery without app updates.** Uploads use Unity Addressables, which download assets to the app on demand, so new experiences appear without rebuilding or re-releasing the app.
- **A prototype app** for iOS and Android to try the content. Users browse and search campaigns, then point their phone at the trigger.
- **Triggers and reactions.** An experience can be set off by an image, a sound or a location. The reaction can be a video, an image, a 3D model or an animation with sound: music, film, 2D and 3D animation, or anything else the creator imagines.

## Campaigns

Each upload is a campaign: a bundle of text about the experience, a map image showing where it takes place, the triggers, and the reactions they launch. Creators customise all of it. Campaigns in the app include "Butterfly - Sweet Like Nectar", "Bugs in the Woods" and "Pow! + Love!". The butterfly campaign is NFT artwork, sold through KnownOrigin: six coloured trigger images launch the AR artwork.

Visioning Lab's goal was a community-driven platform, open to anyone, for history, nature and educational content, and for games in which a creator sends users on a small quest.

## Training the first creators

Visioning Lab provided a group of university interns to create the first content. We taught them the basics of Unity and how to use our tools, so they could make their own AR content, upload it through Addressables and test it in the app.

## Technology

| Part | Technology |
|---|---|
| Creator tools | Unity editor extension |
| Content delivery | Unity Addressables, AWS |
| App | Unity, iOS and Android |
| Triggers | Images, sound, geolocation |
| Content | Video, images, 3D models, 2D and 3D animation, audio |

## Questions

**What is an AR trigger?**
Something in the real world that starts an AR experience when the phone detects it: a printed image, a sound, or being in a particular place.

**Do new experiences need an app update?**
No. Content is uploaded through Unity Addressables to an AWS server and downloaded by the app when needed.

**Can Unusual Technologies build augmented reality apps?**
Yes. We build AR apps for iOS, Android and the web, and the tools to make content for them. See also [Friendly Fox Adventures](/projects/friendly-fox-adventures/).
