---
title: "Co-Play"
type: "projects"
status: live
project_type: "Client"
tags:
  - "computer-vision"
  - "game"
  - "gamification"
  - "health"
  - "science-and-research"
  - "unity"
prominence: 62
featured_image: "/images/projects/co-play.jpg"
banner_image: "/images/projects/banners/co-play.jpg"

overview: "With researchers at the University of Sussex, we built Co-Play, an exercise game for people living with dementia that needs nothing but a webcam: players steer a kite by moving their arms, alone or with a partner, and every round ends in praise, whatever their physical or cognitive ability."

technologies: ["Unity", "Computer Vision", "Pose Detection", "Health & Wellbeing", "Research"]

client:
  name: "University of Sussex"
  logo: "/images/projects/University_of_Sussex_Logo-300x300.webp"

overview_video_id: "R7f10FDJzoY"
key_facts:
  - label: "Who it's for"
    value: "People living with dementia, and the people who play alongside them"
  - label: "Our role"
    value: "Game design, accessible UX, computer-vision movement tracking, development"
  - label: "Equipment"
    value: "A computer and a webcam; no wearables or controllers"
  - label: "Players"
    value: "One or two"
---

{{% carousel title="Playing the kite game" %}}
![Co-Play kite game menu with one- and two-player options, a webcam pose-tracking feed and the prompt to move your arms to steer the kite.](/images/projects/Screen-Recording-2025-10-31-162118-frame-at-0m4s-1024x640.jpg)
![Co-Play kite game in progress with a 39-second timer, a kite collecting stars and the player's tracked pose shown in the corner.](/images/projects/Screen-Recording-2025-10-31-162118-frame-at-0m25s-1024x640.jpg)
![Player raising both arms to steer the Co-Play kite towards a star, with body-tracking points overlaid on the webcam feed.](/images/projects/Screen-Recording-2025-11-11-151156-frame-at-0m2s-1024x640.jpg)
![Co-Play end screen reading 'Player 1 collected 24 stars!', with the kite trailing the stars it collected.](/images/projects/Screen-Recording-2025-10-31-162118-frame-at-1m3s-1024x640.jpg)
{{% /carousel %}}

![Webcam view of a person with arms raised, their body segmented in green and overlaid with a computer-vision pose skeleton.](/images/projects/mask-1024x577.png "How the game sees the player: pose detection and body segmentation")

<!-- writeup -->

## The challenge

Physical activity helps people living with dementia stay well, but many exercise games are built for fit, confident players, with scores that punish mistakes, complicated controls or wearable sensors. Researchers at the University of Sussex wanted a game that people living with dementia could pick up straight away and enjoy, whatever their mobility or memory, and that would give them a reason to move.

## What we built

Co-Play is a kite game played with your body. The player stands in front of a webcam and moves their arms to steer a kite across the sky, collecting stars in a timed round.

- **No equipment to wear.** Computer vision finds the player's body in the webcam image, separates it from the background and tracks the pose of their arms and shoulders. A small window shows players what the game can see.
- **One or two players.** A partner, carer or grandchild can play alongside, which makes the session social as well as physical.
- **Instructions in a single line:** "move your arms to steer the kite".
- **Rewards, not scores to beat.** The round ends by celebrating what the player achieved, for example "Player 1 collected 24 stars!", rather than marking them against a target.

## Designing for every ability

The mechanics were designed to be easy to understand and non-judgemental, and to adapt to a wide range of physical and cognitive ability. There is no way to lose a round. Every round, however it goes, ends with the player being rewarded for what they did.

This builds on our wider work with people living with dementia, including [Co-Cog](/projects/co-cog/), a memory and wellbeing app we co-developed with researchers, clinicians, and people living with dementia and their carers.

## Technology

| Part | Technology |
|---|---|
| Game | Unity |
| Movement tracking | Computer-vision pose detection and body segmentation from a standard webcam |
| Modes | One player, two players |

## Questions

**What is an exergame?**
A game you play by moving your body, designed so the exercise feels like play.

**Does Co-Play need special hardware?**
No. It runs on a computer with an ordinary webcam. There are no wearables, controllers or depth cameras.

**Can Unusual Technologies design games for people with health conditions?**
Yes. We design with researchers and end users so that games and apps work for people with dementia, limited mobility or little experience of technology. See also [Co-Cog](/projects/co-cog/).
