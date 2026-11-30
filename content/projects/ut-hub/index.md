---
title: "UT Hub"
type: "projects"
status: live
project_type: "In-house"
tags: ["web", "ai", "real-time", "multi-tenant"]
prominence: 4
featured_image: "/images/projects/scheduler.jpg"
banner_image: "/images/projects/banners/scheduler.jpg"
aliases:
  - /projects/scheduler/
  - /projects/client-portal/

overview: "As an in-house project, we built UT Hub, the platform that runs all our project management, from scheduling and time tracking to client management: it grew from a spreadsheet into our own Scheduler, then gained a client portal, and is now one Laravel app with AI agents that a person approves, used every day by our team and our clients."

technologies: ["Laravel", "Filament", "Livewire", "Vue.js", "MySQL", "WebSockets", "Multi-tenant", "NeuronAI", "Google Calendar API", "Discord"]

overview_video_id: "v_J1XmMdTEg"
key_facts:
  - label: "Who it's for"
    value: "Our staff, our clients and their project teams, and the external designers we work with"
  - label: "Covers"
    value: "Task sheet and time tracking, project cycles, quotes, approvals, requirements, bug reports"
  - label: "Our role"
    value: "Product design, UX and full-stack development"
  - label: "Platform"
    value: "One Laravel app with four panels: staff, client, dashboard and guest"
  - label: "In use"
    value: "Daily, for every UT project"
---

![Scheduler task sheet listing tasks with estimated dates, tags, assignees, projects and estimated versus logged hours.](/images/projects/scheduler-tasks.png "The task sheet: estimates, assignees and logged hours")

<div class="gallery gallery-2col">

![UT Hub projects list filtered to current projects, showing each project's title and project leader.](/images/projects/scheduler-projects.png "Projects and their leads")

![UT Hub staff navigation with Dashboard, Task Sheet, Roles, Projects and History, and management pages for Users, Work Periods and Work Units.](/images/projects/scheduler-navbar.png "The staff panel")

</div>

<!-- writeup -->

## Why we built our own

In our early days a spreadsheet was enough to manage tasks and projects. As the team grew, project management, time tracking, client feedback and approvals ended up spread across separate tools, with data split between staff and clients. We looked for off-the-shelf tools we could customise to our workflows and found none that covered multi-client projects, accurate time tracking and joined-up approvals. We also planned future products that would need to plug into a project management system. Building our own gave us the flexibility for both.

## How it grew

UT Hub wasn't built in one go. Each part was added when we needed it:

1. **The Scheduler, first version (2022–2023).** An internal task sheet with time tracking: a React front end with a Node back end.
2. **The Scheduler, rebuilt.** We rebuilt it from scratch in Laravel, Livewire and Filament, which let us try ideas much faster.
3. **The client side.** Our clients' side of each project still lived in emails, calls and PDFs, so we built a client project manager: a portal where each client sees their own project and acts on what needs their attention.
4. **UT Hub.** We brought the Scheduler and the client side together into one platform, and added AI agents that work under a person's approval.

## For our team: the task sheet

- **Tasks by priority.** Each project's tasks are ordered by priority, with drag-and-drop reordering, inline editing, notes, assignees and time estimates, in a Vue.js task sheet.
- **Time tracking.** Each person's work periods are recorded against each task, so estimates can be checked against real hours.
- **Cycles.** Projects are planned in cycles, milestones with set dates and deliverables, so everyone can see what is in progress, what is next and what has been delivered.
- **Real time.** The task sheet uses WebSockets through Laravel Broadcasting. When someone edits a task, reorders the list or logs time, everyone else sees it without refreshing, which stops people overwriting each other's work.

## For our clients: the portal

Each client logs in and sees only their own project, with a dashboard showing what needs doing next.

- **Quotes.** A quote holds one or more cycles and optional standalone services, with a price, VAT status and expiry date. When a client accepts, the cycles become official and a snapshot of the agreed scope is saved.
- **Requirements.** A tracker lists what we need from the client, such as brand assets, copy, access or sign-off, each with a due date. Overdue items are highlighted.
- **Change requests and bug reports**, with description, expected behaviour, screenshots and links. We triage each one (approved, declined, sent back for more information or marked as a duplicate), and the client sees its status throughout.
- **Roles.** Approvers accept quotes and sign off work, viewers have read-only access, and feedback-only users get a simple dashboard for change requests and bug reports.

## Approvals both sides can trust

Staff and clients approve each cycle's content separately, and the portal tracks both approvals. If the scope changes after both sides have signed off, a new version is created automatically, so there is always an audit trail without extra admin.

Towards the end of each cycle a review week opens. The client either marks the cycle complete, confirming the deliverables match what was agreed, or flags it as disputed. A disputed cycle stays open until it is resolved, and our team is notified as soon as a dispute is raised.

## AI with a person in charge

A designer interface includes an AI chat built on NeuronAI agents, which can use Gemini, OpenAI or Anthropic models. Designers upload files, discuss a project's direction with the AI and manage attachments within that project. Two agents do specific jobs: DesignerAgent edits documents, and FeedbackReviewAgent reviews incoming bug reports so they arrive clear rather than vague. Neither changes anything until a person approves it. External designers who aren't staff open their projects through secure guest links, without a full account.

## Connected to the tools we already use

- **Google Calendar.** Events, meetings and holidays feed into time estimates, so timelines allow for days when people are away.
- **Discord.** A bot tells team members when tasks are flagged or completed.
- **A REST API** feeds project data into spreadsheets for pricing and reporting, so the same information isn't kept in two places.

## Technology

| Part | Technology |
|---|---|
| Back end | Laravel, Filament, Livewire, MySQL |
| Task sheet | Vue.js |
| Client portal | Filament panels, project-scoped tenants, role-based access |
| Real time | Laravel Broadcasting over WebSockets |
| AI | NeuronAI agents with Gemini, OpenAI or Anthropic models; human approval |
| Integrations | Google Calendar, Discord bot, REST API |
| Hosting | Our own server, deployed with Laravel Forge; backups to AWS S3 |

## Questions

**What happened to the Scheduler and the Client Portal?**
They are both parts of UT Hub. The Scheduler became its staff task sheet and time tracking; the Client Portal is the side our clients log in to.

**Why build a project management tool instead of buying one?**
We couldn't find one that matched how we work across many client projects, and we wanted a system our future products could plug into.

**What happens if a client disagrees that a milestone is finished?**
During the review week they flag the cycle as disputed. It stays open, and our team is notified, until the issue is resolved.

**Can Unusual Technologies build custom business software?**
Yes. We design and build web platforms with real-time collaboration, multi-tenant access and AI agents that people stay in control of, and we run our own business on this one every day. See also [Breez Dental](/projects/breez-dental/), an AI platform we built for dental practices.
