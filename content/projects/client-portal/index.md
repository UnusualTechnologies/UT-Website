---
title: "Client Portal"
type: "projects"
status: live
project_type: "In-house"
tags: ["web", "multi-tenant", "real-time"]
prominence: 4
featured_image: "/images/projects/client-portal.jpg"
banner_image: "/images/projects/client-portal.jpg"

overview: "As an in-house project, we built the Client Portal into UT Hub, the platform we run our studio on: each client logs in to one place to accept quotes, approve milestones, confirm or dispute delivered work, supply what we need and report bugs, replacing scattered emails and PDFs, and our clients use it daily."

technologies: ["Laravel", "Filament", "Vue.js", "MySQL", "WebSockets", "Multi-tenant", "AI"]

key_facts:
  - label: "Who it's for"
    value: "Our clients and their project teams"
  - label: "Part of"
    value: "UT Hub (formerly the Scheduler), our in-house production platform"
  - label: "Our role"
    value: "Product design, UX and full-stack development"
  - label: "Platform"
    value: "Multi-tenant web app on Laravel, Filament and Vue.js"
  - label: "In use"
    value: "Daily, by our team and our clients"
---

<!-- writeup -->

## The challenge

Our [Scheduler](/projects/scheduler/) ran our internal project management, but the client side of each project still lived in emails, calls and shared documents. Quotes went back and forth as PDFs, approvals happened over email, and bug reports arrived in different formats through different channels. We wanted one place where a client could see exactly where their project stands and act on whatever needs their attention.

## What we built

The Client Portal is the multi-tenant, client-facing side of UT Hub, the platform that grew out of the Scheduler. Each client logs in and sees only their own project, with a dashboard showing what needs doing next.

- **Quotes.** A quote holds one or more cycles (milestones) and optional standalone services, with a price, VAT status and expiry date. When a client accepts, the cycles become official and a snapshot of the agreed scope is saved.
- **Work order.** Every cycle has a name, dates and deliverables, laid out as upcoming, in progress and completed.
- **Requirements.** A tracker lists what we need from the client, such as brand assets, copy, access or sign-off, each with a due date. Overdue items are highlighted.
- **Change requests and bug reports**, with description, expected behaviour, screenshots and links.

## Approvals both sides can trust

Staff and clients approve each cycle's content separately, and the portal tracks both approvals. If the scope changes after both sides have signed off, a new version is created automatically, so there is always an audit trail without extra admin.

Towards the end of each cycle a review week opens. The client either marks the cycle complete, confirming the deliverables match what was agreed, or flags it as disputed. A disputed cycle stays open until it is resolved, and the team is notified as soon as a dispute is raised.

Submitted tickets are triaged by us: approved, declined, sent back for more information or marked as a duplicate, with the status visible to the client throughout. Within UT Hub, an AI agent reviews incoming bug reports, with a person approving its output.

## Designed for different stakeholders

Not every client contact needs full control, so each project has three roles:

- **Approvers** accept quotes, approve cycle content, review deliverables and manage requirements.
- **Viewers** have read-only access to cycles, quotes and requirements.
- **Feedback-only users** see a simplified dashboard where they can submit change requests and bug reports.

A project lead keeps full control, while other stakeholders can follow along or give feedback without learning the whole portal.

## Technology

| Part | Technology |
|---|---|
| Back end | Laravel, MySQL |
| Interface | Filament panels, Vue.js |
| Multi-tenancy | Project-scoped tenants with role-based access |
| Real time | Laravel broadcasting over WebSockets |
| AI | Bug-report review agent with human approval |

## Questions

**How does the Client Portal relate to the Scheduler?**
Both are parts of UT Hub. The Scheduler is the internal task sheet and time tracking; the Client Portal is the side our clients log in to.

**What happens if a client disagrees that a milestone is finished?**
During the review week they flag the cycle as disputed. It stays open, and our team is notified, until the issue is resolved.

**Can Unusual Technologies build a multi-tenant web platform for my organisation?**
Yes. We designed and built this platform and run our own business on it every day. See also [Breez Dental](/projects/breez-dental/), an AI clinical note-taking platform for dental practices.
