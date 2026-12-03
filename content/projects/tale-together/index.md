---
title: "Tale Together"
type: "projects"
status: live
project_type: "Client"
tags:
  - "education"
  - "gamification"
  - "science-and-research"
  - "web"
prominence: 35
featured_image: "/images/projects/tale-together.webp"
banner_image: "/images/projects/banners/tale-together.webp"

overview: "For the University of Surrey, we built Tale Together, an online platform that brings children and older people in retirement homes together over video chat to invent a story out loud, which AI then turns into an illustrated storybook they keep, to ease loneliness and build friendships across generations."

technologies: ["Research", "Video Call", "Speech To Text", "AI", "Image Generation", "Unity", "PHP"]

client:
  name: "University of Surrey"

overview_video_id: "BrPFQKEeSKM"

key_facts:
  - label: "Who it's for"
    value: "Children, and older people living in retirement homes"
  - label: "Our role"
    value: "Game and learning design, accessible UX, video calling, speech-to-text and AI integration"
  - label: "First game"
    value: "FlashStory Crafter: take turns telling a story, 60 seconds each"
  - label: "Result for players"
    value: "An AI-illustrated storybook, downloadable as a PDF"
  - label: "Platform"
    value: "Web (Unity), PHP back end"
  - label: "Status"
    value: "Built; user testing by the University of Surrey still to come"
---

![Tale Together process in four icons: two players talk, their speech is transcribed, AI processes it, and a storybook is produced.](/images/projects/process-diagram-1-1024x224.webp "From conversation to storybook")

{{% carousel title="Playing FlashStory Crafter" %}}
![Tale Together game selection screen with two players on video chat and the FlashStory Crafter game explained in four steps.](/images/projects/menu-1-1024x640.webp)
![Tale Together storytelling turn with countdown timers, telling the waiting player their turn comes when the hourglass is passed.](/images/projects/client-turn-1024x640.webp)
![Tale Together 'Time's up!' screen prompting the two players to give their finished story a title.](/images/projects/time-up-1024x640.webp)
{{% /carousel %}}

{{% carousel title="Stories players made" %}}
![Jurassic Cheese Festival, an example Tale Together story with AI-generated cover art of dinosaurs at a cheese stall.](/images/projects/jurassic-cheese-festival-story.webp)
![Luna's Cosmic Adventure, an example Tale Together story with AI-generated art of a whale swimming through space beside a spaceship.](/images/projects/lunas-cosmic-adventure-story.webp)
![The Pigs & The Wolf, an example Tale Together story with AI-generated art of pigs and a wolf beside a forest cottage.](/images/projects/the-pigs-the-wolf-story.webp)
![Dr. Bear's Brilliant Invention, an example Tale Together story with AI-generated art of a bear scientist in a laboratory.](/images/projects/dr-bears-brilliant-invention-story.webp)
{{% /carousel %}}

![Tale Together wireframe flow from player introductions and game selection to the storytelling game, with video chat above the game.](/images/projects/wireframe-1024x177.webp "Wireframes: introductions, game choice, storytelling")

<!-- writeup -->

## The challenge

Many children rarely spend time with older people outside their own family, and many people living in retirement homes have few chances to talk with younger generations. Loneliness is common on one side; on the other, children miss out on what older people can teach them.

The University of Surrey asked us to build a way for the two groups to meet and play together online. It had to be easy for a young child and for an older person who may never have used a video call.

## What we built

Tale Together is a web platform with two halves on one screen: a video and audio call, so players can see and hear each other, and a game they play together. The first game is FlashStory Crafter, and the platform is designed so more games can be added.

1. The game offers a starting point, such as a setting and a time period. The story itself is up to the players.
2. Players take turns to tell the next part out loud, 60 seconds each, passing a virtual hourglass between them.
3. Speech-to-text writes down what they say as they speak.
4. When time is up, the players give their story a title.
5. AI tidies the transcript into a finished story and creates a cover illustration. The book appears in the game and downloads as a PDF to keep.

## Designed for both generations

Neither group should feel the game was made for the other. The interface is colourful and simple, and the storytelling is all spoken, so nobody has to type or read long text. The turn timer and hourglass make it clear whose go it is and give each player an equal share, so a quieter player always gets space and an older player can encourage and guide without taking over.

## Learning through storytelling

Telling a story with someone else is a lesson in itself: listening, building on another person's idea, finding words under gentle time pressure. For children it practises speaking and imagination with an adult who has time to listen. For older people it is a chance to share what they know and be valued for it. The finished storybook gives both players something to show for it, and a reason to meet again.

## Where it stands

We have built the platform and the first game. The University of Surrey is yet to test it with children and older people, so there are no results to report yet.

## Technology

| Part | Technology |
|---|---|
| Platform | Unity for the web, PHP back end |
| Communication | Video and audio calling |
| Storytelling | Real-time speech-to-text |
| AI | Story formatting and cover illustration generation |
| Output | Downloadable PDF storybook |

## Questions

**What is Tale Together?**
An online platform where a child and an older person meet over video chat and make up a story together, which AI turns into an illustrated book.

**Do players need to type or read much?**
No. The story is told out loud, and speech-to-text and AI do the writing.

**Can Unusual Technologies build accessible platforms for research projects?**
Yes. We have built tools with university researchers for children, older people and people living with dementia. See also [Co-Cog](/projects/co-cog/) and [Co-Play](/projects/co-play/).
