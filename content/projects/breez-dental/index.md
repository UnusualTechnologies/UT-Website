---
title: "Breez Dental"
type: "projects"
status: live
project_type: "Client"
tags:
  - "ai"
  - "health"
  - "windows"
prominence: 70
featured_image: "/images/projects/breez-dental.png"
banner_image: "/images/projects/banners/breez-dental.webp"

overview: "For Bosco Dental Studio, a dental practice in Scotland, we designed and built Breez, an AI note-taking service now on sale to dental practices, which listens to appointments through a dual-microphone set-up and, using an audio algorithm we invented, has structured clinical notes ready in under a minute on average. It is designed to help practices meet their UK GDPR duties and the GDC Standards."

technologies: ["AI", "Speech to text", "Audio processing", "Native", ".NET", "PHP", "Laravel"]

client:
  name: "Bosco Dental Studio"
  website: "https://bree-z.com/"

overview_video_id: "9dfGM5TgH0g"

key_facts:
  - label: "Product"
    value: "Breez, AI clinical note-taking for dentists, on the market at bree-z.com"
  - label: "Our role"
    value: "Product design, audio R&D, desktop app, back end, AI integration, clinic trials"
  - label: "Speed"
    value: "Notes ready in under a minute on average, faster than competing services"
  - label: "Tested with"
    value: "3 dentists and about 50 patients, then a two-week field test"
  - label: "Platform"
    value: "Cross-platform desktop app (Avalonia), shipped as an EV-signed Windows installer; Laravel back end"
  - label: "Hardware"
    value: "Two 17 g wireless microphones, 200 m range, six hours per charge, plug-and-play USB-C receiver"
  - label: "Data protection"
    value: "Designed for UK GDPR duties and the GDC Standards; data stored in the UK and EU, encrypted in transit and at rest"

testimonial:
  quote: "They were bouncing ideas back and forth, asking us for our opinion about design features as well as functionality of the product."
  full_text: |
    Hi, I'm Agnieszka. And this is Bernard. And we're both owners of Bosco Dental Studio, which is a dental practice here in Scotland.

    The great thing about Unusual Technology is that they helped us create a new software to streamline how the reception works and to remove all the inefficiency within the dental clinic. After Unusual Technology implemented our software here, it helped us remove 20% of all the errors and streamline the whole process.

    We really loved how Unusual Technology has been very approachable in helping us complete the project. They were bouncing ideas back and forth, asking us for our opinion about design features as well as functionality of the product. They ensured that we were really happy before finally completing the project. And communication with them was very easy throughout.
  person_name: "Agnieszka & Bernard"
  person_title: "Owners"
  person_org: "Bosco Dental Studio"
  video_id: "KnDEyLdO9lk"
---

{{% carousel title="Breez in use" %}}
![Breez desktop app processing an exam across three appointment tabs, beside a support chat about fixing a misheard dental term.](/images/projects/Screenshot-2025-11-12-145319-768x793.png "Three appointments processed side by side")
![Breez desktop app showing structured exam notes, including BPE scores and recall interval, with Save & Copy and Redo buttons.](/images/projects/Screenshot-2025-11-12-145448-768x789.png "Structured notes, ready to copy into the patient record")
![Breez admin view of AI-generated clinical notes from a ChatGPT prompt, with complaint, dental findings and treatment plan.](/images/projects/Screenshot-2025-11-12-152814-768x546.png "Prompt and model management")
![Breez marketing copy for voice-powered dental notes, describing voice recognition built for dental terminology and a supplied microphone.](/images/projects/Screenshot-2025-05-28-143229.png "Breez is sold as a subscription, with the microphone supplied")
{{% /carousel %}}

<!-- writeup -->

## The challenge

Dentists spend a large part of each day writing clinical notes. Bosco Dental Studio wanted a tool that would write them during the appointment, so the dentist could look at the patient instead of the keyboard.

Off-the-shelf transcription couldn't do it. A dental surgery is noisy, with drills, suction and several people talking, and the notes need dental terms and a fixed clinical structure. The records are also among the most sensitive data there is.

## What we built

- **A desktop app**, built cross-platform with Avalonia and shipped to practices as an EV-signed Windows installer. It records the appointment, and the structured note is ready seconds after the dentist presses Stop. Several appointments can be processed side by side, and the dentist can correct a misheard term, then save and copy the notes into the practice's records.
- **A dual-microphone set-up** with our own audio processing, which separates the dentist's voice from the patient's.
- **Structured clinical notes**, including the complaint, findings, BPE scores, recall interval, risk classification and treatment plan.
- **A back end that can switch AI providers.** We benchmarked speech-to-text services (FalAI, AssemblyAI, Deepgram) and language models (OpenAI, Claude, Gemini) for speed, accuracy, cost and their rules on medical use. Breez can move to a better or cheaper model without being rebuilt.
- **Admin tools** to manage prompts, track which model produced each note, and teach the system dental terms.

## Built for patient data

Breez is designed to help practices meet their UK GDPR duties and the GDC Standards. Data is stored and processed in the UK and the EU, encrypted in transit and at rest, and staff access to recordings, transcripts and notes is logged. Patients' names and other identifying details are removed from transcripts and notes, audio recordings are deleted 30 days after recording, and data is never used for marketing or to train AI models. Clinicians confirm once a day in the app that patients have been told and asked for permission, as the GDC requires. The desktop app ships as an EV-signed installer, so practice IT teams can trust where it came from.

## Proving it in real clinics

Two questions had no answer at the start. Could two microphones reliably tell a dentist from a patient in a working surgery, even when both voices reach both microphones? And could the audio be processed fast enough to be useful without losing the context needed for accurate notes?

We answered both with the people who would use Breez. A controlled trial with several microphone types, 3 dentists and about 50 patients showed that two channels plus our own software logic told speakers apart far better than a single microphone.

For speed, we invented a new audio processing algorithm. We tested each version in the lab against a benchmark dataset, measuring how fast it was and how accurate the notes were, then took the best versions into a two-week field test in the practice. The result: notes ready in under a minute on average, faster than competing services.

## From trial to market

Breez went from active development in the autumn to a full service rollout the following summer. It went beyond the first version the client had planned, and the client funded further work with us: quality-of-life improvements and more dental topics in the admin system. Breez is now sold to dental practices at [bree-z.com](https://bree-z.com/) as a subscription with a 30-day free trial. Each practice gets two 17 g wireless microphones, one for the dentist and one by the patient's chair, with a 200 m range and six hours of recording per charge, plus a plug-and-play USB-C receiver for any Windows PC. Drill and suction noise is filtered out in real time. Notes are copied into the practice's own software, and Breez works alongside Open Dental, Software of Excellence, Dentally, Carestream Dental, Systems for Dentists, Dentrix and Eaglesoft. The aim is to save each dental professional more than five hours a week.

## Working with the practice

Bosco Dental Studio first hired us to build a [reception triage tool](/projects/bosco-dental-studio/), which the owners say removed 20% of errors at reception. Their video below is about that first project; Breez grew out of the same working relationship.

## Technology

| Part | Technology |
|---|---|
| Desktop app | .NET with Avalonia (cross-platform), EV-signed Windows MSI installer |
| Audio | Dual-microphone capture, custom speaker separation, our own audio processing algorithm |
| Back end | PHP (Laravel), Filament admin, multi-tenant web app |
| Speech to text | FalAI, AssemblyAI, Deepgram |
| Note writing | OpenAI, Claude, Gemini |

## Questions

**What does Breez do?**
It records a dental appointment, separates the dentist's voice from the patient's, and writes structured clinical notes with AI.

**How is patient data protected?**
Breez is designed to help practices meet their UK GDPR duties and the GDC Standards. Data is stored in the UK and the EU, encrypted in transit and at rest, identifying details are removed from transcripts and notes, audio is deleted after 30 days, and nothing is used to train AI models.

**Can Unusual Technologies build health software that handles patient data?**
Yes. We have built clinical tools for dental practices and the NHS, tested them with the clinicians and patients who use them, and designed them around data-protection rules. See also [Co-Cog](/projects/co-cog/).
