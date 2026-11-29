---
title: "AI Tools"
type: "projects"
status: live
project_type: "Prototype"
tags:
  - "ai"
  - "productivity"
prominence: 20
featured_image: "/images/projects/ai-tools.webp"
banner_image: "/images/projects/banners/ai-tools.webp"

overview: "As an in-house R&D project in 2023, we tested generative AI tools (DALL·E 3, ChatGPT, ElevenLabs and Whisper) across our own work and found that AI voice-overs were good enough to fool the testers of our Co-Cog app, while illustration still needs an artist for consistency."

technologies: ["AI", "ChatGPT", "DALL·E 3", "ElevenLabs", "Whisper", "Prompt engineering", "Fine-tuning"]

key_facts:
  - label: "Who it's for"
    value: "Our own team and clients deciding where AI helps"
  - label: "Our role"
    value: "In-house R&D across image, voice, speech recognition and language models"
  - label: "Tools tested"
    value: "DALL·E 3, ChatGPT, ElevenLabs, OpenAI Whisper"
  - label: "Used in"
    value: "AI voice-overs during early development of the Co-Cog app"
  - label: "When"
    value: "2023"

overview_image:
  src: "/images/projects/AI_ProjectCard.webp"
---

{{% carousel title="Illustrating survey questions with DALL·E 3" %}}
![DALL·E 3 illustration of a man in a shirt and tie slipping on a wet floor, made for the question 'Have you had a fall recently?'](/images/projects/AI_Tools_SlippingOver.webp "Have you had a fall recently?")
![DALL·E 3 attempt at 'Are you satisfied with your life?': a puzzled man surrounded by question marks and thought bubbles.](/images/projects/AI_Tools_Satified.webp "Are you satisfied with your life?")
{{% /carousel %}}

{{% carousel title="DALL·E 3 depicting AI" %}}
![DALL·E 3 portrait depicting AI: a woman with robotic plates on her face and a mechanical neck, against a green background.](/images/projects/AI_Image_2.webp)
![DALL·E 3 flat illustration depicting AI: a man working at a computer beside a desktop robot assistant.](/images/projects/AI_Image_3.webp)
![DALL·E 3's take on the future of AI: a woman on a mountain top overlooking a glowing futuristic city and holographic icons.](/images/projects/AI_Image_1-768x768.webp "DALL·E 3's take on the future")
{{% /carousel %}}

<!-- writeup -->

## The brief

In 2023 we used generative AI tools across several of our projects and in our own office work. We wanted to know, from real use rather than demos, where they save time and where they fall short: illustration, voice-overs, speech recognition, form and grant writing, and day-to-day research.

## Illustration with DALL·E 3

For one app's questionnaire, we tried illustrating each question to make it easier to read. A concrete question such as "Have you had a fall recently?" worked: a person slipping over. An abstract one such as "Are you satisfied with your life?" did not. The images looked good but often didn't complement the question.

Better prompts helped. A useful prompt sets the art style, the age and look of the person, the colours and the backdrop. We asked ChatGPT to describe an illustration that would suit each question, and used that as the prompt.

Consistency was the real limit. Keeping one style across more than 50 illustrations was too much to ask, where a single artist does it naturally. AI images are useful for quick concepts, briefing an artist, or where consistency doesn't matter: this page's project card was made with AI.

## Voice-overs and speech recognition

Text-to-speech has been around for a long time (Microsoft Sam on Windows XP), but AI voices are far more natural. The best service we found was ElevenLabs, which offers many voice types and can train a model on a recording of your own voice.

{{< audio src="/audio/projects/MicrosoftSamTTS.mp3" >}}

{{< audio src="/audio/projects/AI_Tools_TTSSection.mp3" >}}

{{< audio src="/audio/projects/Victoria.mp3" >}}

{{< audio src="/audio/projects/Oswald.mp3" >}}

The clips above compare Microsoft Sam with AI-generated voices. In the early development of our [Co-Cog](/projects/co-cog/) app, we wanted the questions read aloud for accessibility. The questions kept changing, so generating the audio with AI saved re-recording, and our testers didn't realise the voices were generated. The drawback is delivery: a line can sound too assertive or relaxed, or stress the wrong word, though generating it again often fixes this.

For speech recognition, OpenAI's Whisper is available to developers, and its open-source code has been ported to platforms including Unity.

## Teaching ChatGPT about our company

We tried using ChatGPT for application and grant writing. Given only the application, it wrote generic answers that didn't show our strengths. Feeding it our past projects worked better, but still needed editing and was barely faster than writing ourselves.

To get past the limits on how much it could take in, we combined prompt engineering and fine-tuning with a system that stored our company information in levels of detail. ChatGPT first knew only that we have, for example, AI, VR and AR projects; when a question was about VR, it loaded the VR detail before answering. We paused the work when OpenAI announced custom GPTs, which offered a no-code way to do much the same.

We also found ChatGPT better than a web search for compiling information, such as a list of screen aspect ratios for five iPhone models, though its knowledge stops at a cut-off date. It helps with proofreading too: a few lines it suggested made it into this page.

## What we learned

- Detailed prompts make the difference, and writing them takes trial and error.
- AI is useful for straightforward, time-consuming tasks.
- For accurate, consistent illustration, a skilled artist is still needed.
- AI voices are now convincing and easy to add to an app.

## Technology

| Part | Technology |
|---|---|
| Images | DALL·E 3, with prompts written by ChatGPT |
| Voice | ElevenLabs |
| Speech recognition | OpenAI Whisper |
| Writing | ChatGPT, prompt engineering, fine-tuning, tiered company data |

## Questions

**Can AI replace an illustrator?**
Not where consistency matters. In our tests DALL·E 3 couldn't hold one style across more than 50 images, and struggled with abstract ideas.

**Are AI voice-overs good enough for a real app?**
In our experience, yes. Testers of the Co-Cog app didn't notice the voices were generated.

**Can Unusual Technologies add AI to our product?**
Yes. We have built AI into client products, for example the clinical note-taking in [Breez Dental](/projects/breez-dental/).
