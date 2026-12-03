---
title: "RAF Museum Debate Table"
type: "projects"
status: live
project_type: "Client"
tags:
  - "cms"
  - "installation"
  - "projection-mapping"
  - "unity"
prominence: 90
featured_image: "/images/projects/raf-museum.webp"
banner_image: "/images/projects/banners/raf-museum.webp"

overview: "The RAF Museum's interactive Debate Table, a large octagonal touchscreen run by nine projectors and eight touch foils, had lagged and crashed since it was installed in 2018; we found the fault deep in a third-party touch library and fixed it, and the museum, impressed, kept funding further jobs until we had replaced all of the original build, hardware and software."

technologies: ["Unity", "Multi-touch", "Projection Mapping", "Multi-Screen", "Concurrency", "AV hardware"]

client:
  name: "RAF Museum"
  logo: "/images/projects/Royal_Air_Force_Museum_logo-300x300.webp"

overview_video_id: "BPdT9jE_Ssg"

key_facts:
  - label: "Venue"
    value: "Royal Air Force Museum"
  - label: "Hardware"
    value: "Octagonal table, 9 projectors, 8 USB touch foils, 2 PCs"
  - label: "Our role"
    value: "Diagnosis, rewrite of the touch library, stress testing, hardware advice, on-site AV server replacement"
  - label: "Load"
    value: "Over 120 simultaneous touches across 8 displays"
  - label: "Working together"
    value: "Repeat funding: several jobs, mid 2024 to March 2026, until all of the original hardware and software was replaced"

testimonial:
  quote: "They just know their stuff and I was really impressed. We will definitely work with Unusual Technologies again."
  full_text: |
    Hi, my name's Karen and I'm the Digital Interpretation Manager at the RAF Museum. One of my main jobs is to manage the audiovisual and digital experiences that we have in the galleries so that they continue to work for our visitors on a daily basis.

    One of the digital experiences that I manage at the museum is the Debate Table. Now, the Debate Table is a large octagonal touchscreen. The system consists of nine projectors, eight USB touch foils, and two PCs which run a Unity programmed, interactive game for our visitors to learn about certain topics. Anyway, since it was installed back in 2018, it's never really quite worked as well as it should have. It would slow down, it would get jittery, it would crash, and all things which, despite working with the original developers, we never quite got fixed and left the table still, difficult to use and unworkable.

    So, the original developers, although they did try, nothing was really resolved and they really struggled until eventually, they got tied up with other projects and moved on, which left us with the table, which I still wanted to fix. So I had to get a budget and that's when I found and recruited Unusual Technology to help us with this difficult project.

    Working with Unusual Technology was great. They were a good team. They communicated very well. They would respond to emails in a timely manner. They, if anything, they were quite patient with us, as there was a number of, access issues at the start of the project. So they're quite patient while we tried to resolve all them in-house. And they were honest in respect of what the budget was and were able to manage our expectations, in accordance to what they would be able to achieve because not only, the main priority was to get the table fixed, but we did have a list of other enhancements which we would like to implement to make the experience better for our visitors. But, you know, give… what the budget would allow, sorts of things. So, they were very honest and managed our expectations quite well. And they were good at, advising on, other aspects of the system. So looking at the bigger picture, looking at the hardware, and, and how we could maybe improve on that.

    We will definitely work with Unusual Technology again. As I mentioned earlier, we are still after having some enhancements done to the table and of course, Unusual Technologies will be the team to do that for us. They… I was really impressed with their knowledge, their technical know-how, and how they picked up someone else's code and just managed to solve the problems for us which we've been struggling with for… for quite a while. So, they just know their stuff and I was really impressed. Definitely work with them again.
  person_name: "Karen"
  person_title: "Digital Interpretation Manager"
  person_org: "RAF Museum"
  video_id: "LR_pFowzsKE"
---

{{% carousel %}}
![The RAF Museum's octagonal debate table mid-debate, with a 04:20 countdown, argument cards and Send to Speaker buttons.](/images/projects/RAF_Table-1-768x361.webp "A debate in progress")
![The ceiling-mounted rig of nine projectors above the RAF Museum debate table.](/images/projects/RAF_Projectors-768x576.webp "The nine-projector rig")
![The debate table showing an 89% vote result for Debate 2, on whether robots making battlefield decisions would cost more lives.](/images/projects/RAF_Table-2-768x446.webp "Live voting results")
{{% /carousel %}}

## The table in use

{{< youtube zNL6NsXiEAQ >}}

<!-- writeup -->

## The challenge

The Debate Table is a gallery exhibit where school groups and visitors argue both sides of a question, such as whether robots making battlefield decisions would cost or save lives. Players gather around the octagonal table, pick argument cards, send them to the speaker, and vote, against a countdown. It runs on nine projectors, eight USB touch foils and two PCs, with a Unity game built by another developer. The exhibit is supported by Northrop Grumman.

From its installation in 2018 the table slowed down, juddered and crashed. The original developers tried and couldn't fix it, then moved on to other work. The museum's Digital Interpretation Manager found a budget and brought us in to pick up someone else's code and make it work.

## Finding the fault

The table was built for over 120 simultaneous touches across eight displays, far more than most touch software is ever asked to handle. The cause could have been almost anything: a memory leak in the game code, the hardware, identical touch devices sending clashing IDs, or a flaw in TouchScript, the open-source touch library underneath.

We rebuilt the eight-display setup as a virtual test rig and wrote scripts that fired touches at it for days at a time. Then we tested each idea in turn. Fixing memory leaks and ID clashes helped, but the crashes continued, which pointed at the library itself.

## The fix

TouchScript turned out not to be thread-safe. Under heavy load from several devices at once, two parts of the code could change the same data at the same moment, corrupting it until the game fell over. Nothing in the library's documentation covered this.

We went through the library's source, found the unsafe sections and rewrote them with locking and other concurrency controls, without breaking the features the game relied on. Back on the test rig, days of simulated play produced no slowdowns and no crashes: the instability was gone.

## One fix led to the next

This wasn't one big contract. The museum first brought us in with a budget to make the table stable. Fixing the software was the priority, but it also had a list of improvements it wanted. We were open about what each budget could cover, advised on the hardware and the wider system, and planned the work around access to the gallery.

The museum was impressed with the first fix, so it found further funding and brought us back, and then again. Each job tackled more of the original system, until, job by job, we had replaced all of the original build, both hardware and software. In one of those jobs we replaced a failing AV server on site: we moved the existing graphics card into the new machine, reused the power, AV and network cabling, and returned the old chassis to the museum rather than scrapping it. The visit followed a written risk assessment and method statement.

As the museum's Digital Interpretation Manager put it, "they just know their stuff and I was really impressed".

## Technology

| Part | Technology |
|---|---|
| Game | Unity |
| Touch input | TouchScript, rewritten by us to be thread-safe |
| Hardware | 9 projectors, 8 USB touch foils, 2 PCs |
| Testing | Virtual eight-display rig, multi-day automated stress tests |

## Questions

**Can you fix interactive exhibits that someone else built?**
Yes. The RAF Museum's Debate Table had defeated its original developers for years. We read their code, found the real cause and fixed it.

**What was actually wrong with the table?**
A thread-safety flaw in the open-source TouchScript library. With over 120 touches arriving from eight devices, its data became corrupted and the game crashed.

**Was this one project?**
No. It was several separately funded jobs from mid 2024 to March 2026. The museum kept bringing us back because each one worked, until we had replaced all of the original hardware and software.

**Do you work with museum hardware on site?**
Yes. We advise on hardware, replace failing machines and reuse what is already installed where we can, under a written risk assessment.
