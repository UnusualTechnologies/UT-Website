---
title: "ESCG Beacons"
type: "projects"
project_type: "Client"
tags:
  - "android"
  - "bluetooth"
  - "ios"
description: "A Bluetooth beacon app for East Sussex College that alerts users when they enter a new area and displays the department's website."
status: unlisted
prominence: 0
featured_image: "/images/projects/escg-beacons-1.webp"
banner_image: "/images/projects/escg-beacons-banner.webp"

overview: "For East Sussex College Group, we built ESCG Beacons, an iOS and Android app that detects Bluetooth beacons placed around the college, alerts visitors when they enter a new area and opens that department's web page in an in-app browser."

technologies: ["Flutter", "Dart", "Bluetooth Low Energy", "Eddystone", "Android", "iOS"]

try_it:
  links:
    - label: "Get it on Android"
      url: "https://play.google.com/store/apps/details?id=com.ellioteserin.beacon_app"
    - label: "Get it on Apple"
      url: "https://apps.apple.com/us/app/escg-beacons/id1568267847"

client:
  name: "East Sussex College"
  website: "https://www.escg.ac.uk/"

overview_video_id: "k6PA73ssIgw"

key_facts:
  - label: "Who it's for"
    value: "People moving around East Sussex College Group sites"
  - label: "Our role"
    value: "Development of the iOS and Android app"
  - label: "Platform"
    value: "Flutter app on the App Store and Google Play"
  - label: "Hardware"
    value: "Bluetooth Low Energy beacons using the Eddystone protocol"
  - label: "Hardest problem"
    value: "Keeping iOS listening for beacons in the background without draining the battery"
---

{{% carousel title="The app" %}}
![ESCG Beacons app on Android showing the East Sussex College ESC Lewes welcome page in its in-app browser.](/images/projects/escg-beacons-1.webp)
![ESCG Beacons side menu with Nearby and Saved tabs, listing East Sussex College web pages from detected beacons.](/images/projects/escg-beacons-2.webp)
![Nearby tab of the ESCG Beacons app listing four beacon-linked pages, including Lewes Creative and Digital Technologies.](/images/projects/escg-beacons-3.webp)
![ESCG Beacons app loading screen, with the East Sussex College bird logo on a grey-blue background.](/images/projects/escg-beacons-4.webp)
{{% /carousel %}}

![A small white square Bluetooth Low Energy beacon with a twist-off battery cover, marked E81 in pen.](/images/projects/escg-beacons-beacon.jpg "A physical BLE beacon")

<!-- writeup -->

## The brief

East Sussex College Group wanted an app that notices when someone walks into a new area of the college, alerts them, and shows off that department's website in a built-in browser. The trigger would be small Bluetooth beacons placed around the campus.

## What we built

We built the app for both iOS and Android from a single Flutter codebase, written in Dart. When the phone detects a beacon, the app alerts the user and opens the matching college web page, such as the ESC Lewes welcome page or Lewes Creative and Digital Technologies.

A side menu has two tabs:

- **Nearby** lists the pages linked to the beacons the phone has detected.
- **Saved** holds the pages the user has saved.

## Keeping iOS awake

The hardest part was iOS. To alert someone the moment they walk past a beacon, the app has to stay "awake" in the background, including when the phone isn't being used, and iOS strictly limits what background apps can do. The common workarounds, used by many third-party apps such as alarm clocks, are also major battery drains.

## How beacons work

The project centred on Bluetooth Low Energy (BLE) beacons using Google's Eddystone protocol. Each beacon broadcasts small radio packets containing a URL. The app picks up the packet, reads the URL and displays that website.

Although it was a fairly short project, it gave us a wide range of Bluetooth skills and took us into some of the more complex parts of mobile development, such as background behaviour on iOS.

## Technology

| Part | Technology |
|---|---|
| App | Flutter, Dart, for iOS and Android |
| Beacons | Bluetooth Low Energy, Eddystone URL packets |
| Content | College web pages in an in-app browser |
| Distribution | App Store, Google Play |

## Questions

**What is a Bluetooth beacon?**
A small battery-powered radio transmitter that repeatedly broadcasts a short message, here a web address, which nearby phones can pick up.

**Does the app work on both iPhone and Android?**
Yes. It was built once in Flutter and published on the App Store and Google Play.

**Can Unusual Technologies build apps that respond to where people are?**
Yes. See [Friendly Fox Adventures](/projects/friendly-fox-adventures/), an augmented-reality game played on real nature trails.
