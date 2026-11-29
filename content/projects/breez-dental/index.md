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

overview: "For Bosco Dental Studio, a dental practice in Scotland, we designed and built Breez, a subscription service that listens to dental appointments through a dual-microphone set-up and writes the clinical notes with AI, so dentists spend less time on admin; it handles sensitive patient data to GDPR, HIPAA and GDC requirements."

technologies: ["AI", "Speech to text", "Audio processing", "Native", ".NET", "PHP", "Laravel"]

client:
  name: "Bosco Dental Studio"
  website: "https://www.breez-dental.com/"

overview_video_id: "9dfGM5TgH0g"

key_facts:
  - label: "Product"
    value: "Breez, AI clinical note-taking for dentists, sold by subscription"
  - label: "Our role"
    value: "Product design, audio R&D, desktop app, back end, AI integration, clinic trials"
  - label: "Tested with"
    value: "3 dentists and about 50 patients, then a two-week field test"
  - label: "Platform"
    value: "Windows desktop app (EV-signed installer), cloud back end"
  - label: "Data protection"
    value: "GDPR, HIPAA and GDC requirements"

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

- **A Windows desktop app** that records the appointment and shows the notes when it ends. Several appointments can be processed side by side, and the dentist can correct a misheard term, then save and copy the notes into the practice's records.
- **A dual-microphone set-up** with our own audio processing, which separates the dentist's voice from the patient's.
- **Structured clinical notes**, including the complaint, findings, BPE scores, recall interval, risk classification and treatment plan.
- **A back end that can switch AI providers.** We benchmarked speech-to-text services (FalAI, AssemblyAI, Deepgram) and language models (OpenAI, Claude, Gemini) for speed, accuracy, cost and their rules on medical use. Breez can move to a better or cheaper model without being rebuilt.
- **Admin tools** to manage prompts, track which model produced each note, and teach the system dental terms.

## Built for patient data

Every note and recording is processed and stored securely, and Breez was built to GDPR, HIPAA and GDC requirements. The desktop app ships as an EV-signed installer, so practice IT teams can trust where it came from.

## Proving it in real clinics

Two questions had no answer at the start. Could two microphones reliably tell a dentist from a patient in a working surgery? And could the audio be processed in real time without losing clinical accuracy?

We answered both with the people who would use Breez. A controlled trial with 3 dentists and about 50 patients showed the dual-microphone approach worked and gave a clear improvement. We then refined the real-time processing in the lab and took the best versions into a two-week field test in the practice. Breez went beyond the first version the client had planned, and the client funded further development.

## Working with the practice

Bosco Dental Studio first hired us to build a [reception triage tool](/projects/bosco-dental-studio/), which the owners say removed 20% of errors at reception. Their video below is about that first project; Breez grew out of the same working relationship.

## Technology

| Part | Technology |
|---|---|
| Desktop app | .NET, Windows, EV-signed MSI installer |
| Audio | Dual-microphone capture, custom speaker separation and real-time processing |
| Back end | PHP (Laravel), multi-tenant web app |
| Speech to text | FalAI, AssemblyAI, Deepgram |
| Note writing | OpenAI, Claude, Gemini |

## Questions

**What does Breez do?**
It records a dental appointment, separates the dentist's voice from the patient's, and writes structured clinical notes with AI.

**How is patient data protected?**
Notes and recordings are processed and stored securely, to GDPR, HIPAA and GDC requirements.

**Can Unusual Technologies build health software that handles patient data?**
Yes. We have built clinical tools for dental practices and the NHS, tested them with the clinicians and patients who use them, and designed them around data-protection rules. See also [Co-Cog](/projects/co-cog/).
