---
title: "Scheduler"
type: "projects"
status: live
project_type: "In-house"
tags: ["web", "ai", "real-time", "multi-tenant"]
prominence: 3
featured_image: "/images/projects/scheduler.jpg"
banner_image: "/images/projects/banners/scheduler.jpg"

overview: "As an in-house project, we built the Scheduler, now UT Hub, the platform we run our studio on: a real-time task sheet with time tracking, projects planned in cycles, AI design and feedback agents that a person approves, and portals for our clients, all in one Laravel app that our team and clients use every day."

technologies: ["Laravel", "Filament", "Livewire", "Vue.js", "MySQL", "WebSockets", "NeuronAI", "Google Calendar API", "Discord"]

overview_video_id: "v_J1XmMdTEg"
key_facts:
  - label: "Who it's for"
    value: "Our staff, our clients and the external designers we work with"
  - label: "Our role"
    value: "Product design and full-stack development"
  - label: "Platform"
    value: "Laravel web app with four panels: staff, client, dashboard and guest"
  - label: "AI"
    value: "Design and bug-report agents, with a person approving each change"
  - label: "In use"
    value: "Daily, for every UT project"
---

![Scheduler task sheet listing tasks with estimated dates, tags, assignees, projects and estimated versus logged hours.](/images/projects/scheduler-tasks.png "The task sheet: estimates, assignees and logged hours")

<!-- writeup -->

## The challenge

In our early days a spreadsheet was enough to manage tasks and projects. As the team grew, project management, time tracking, client feedback and approvals ended up spread across separate tools, with data split between staff and clients. We looked for off-the-shelf tools we could customise to our workflows, and found none that covered multi-client projects, accurate time tracking and joined-up approvals. We also planned future products that would need to connect to a project management system. Building our own gave us the flexibility for both.

The first version, used in 2022 and 2023, was a React front end with a Node back end. We then rebuilt it from scratch in Laravel, Livewire and Filament, which let us try ideas much faster. It has since grown into UT Hub.

## What we built

One Laravel codebase with four panels:

- **A staff task sheet** in Vue.js. Each project's tasks are ordered by priority, with drag-and-drop reordering, inline editing, notes on each task, assignees and time estimates. Built-in time tracking records each person's work periods against each task.
- **Cycles.** Projects are planned in cycles, milestones with set dates and deliverables, so everyone can see what is in progress, what is next and what has been delivered.
- **Client portals.** Each client sees only their own project, where they accept quotes, approve cycles and report bugs. See the [Client Portal](/projects/client-portal/).
- **A dashboard and guest access.** External designers who aren't staff open their projects through secure links, without a full account.

## Real-time collaboration

The task sheet uses WebSockets through Laravel Broadcasting to keep everyone in sync. When someone edits a task, reorders the list or logs time, the change appears for everyone else without a page refresh. That cuts the risk of people overwriting each other's work in the same project.

## AI with a person in charge

A designer interface includes an AI chat, built on NeuronAI agents that can use Gemini, OpenAI or Anthropic models. Designers upload files, discuss a project's direction with the AI and manage attachments, all within that project. Two agents do specific jobs: DesignerAgent edits documents, and FeedbackReviewAgent reviews bug reports so they arrive clear rather than vague. Neither changes anything until a person approves it.

## Connected to the tools we already use

- **Google Calendar.** Events, meetings and holidays feed into time estimates, so timelines allow for days when people are away.
- **Discord.** A bot tells team members when tasks are flagged or completed.
- **A REST API** feeds project data into spreadsheets for pricing and reporting, so the same information isn't kept in two places.

## Technology

| Part | Technology |
|---|---|
| Back end | Laravel, Filament, Livewire, MySQL |
| Task sheet | Vue.js |
| Real time | Laravel Broadcasting over WebSockets |
| AI | NeuronAI agents with Gemini, OpenAI or Anthropic models; human approval |
| Integrations | Google Calendar, Discord bot, REST API |
| Hosting | Our own server, deployed with Laravel Forge; backups to AWS S3 |

## Questions

**Why build a project management tool instead of buying one?**
We couldn't find one that matched how we work across many client projects, and we wanted a system our future products could plug into.

**Do clients use it too?**
Yes. Clients log in to their own project portal, and external designers get guest access through secure links.

**Can Unusual Technologies build custom business software?**
Yes. We design and build web platforms with real-time collaboration, multi-tenant access and AI agents that people stay in control of. See also [Botsworth](/projects/botsworth/), the AI assistant that helps run our studio.
