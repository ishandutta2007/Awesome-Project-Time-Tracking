# Awesome-Project-Time-Tracking

# Top Project Time Tracking Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Billable Hours, Project Budgets & Self-Hosted Timesheet Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Project Time Tracking**. These tools help teams record hours against clients, projects, and tasks—then turn those records into timesheets, budgets, and invoices—without the guesswork of manual spreadsheets.

**Examples** include Toggl Track, Harvest, Clockify, QuickBooks Time, Hubstaff, Time Doctor, Everhour, Replicon, Paymo, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature and credible open-source foundation**, led by **Kimai**—a project with nearly two decades of development, 5,000+ GitHub stars, and a feature set that covers timesheets, invoicing, budgets, and role-based access . **Solidtime** offers a modern, self-hosted alternative with a native desktop app and automatic activity tracking . **Traggo** takes a tag-based approach for teams that find rigid project hierarchies too constraining . **Ever Gauzy** embeds time tracking within a broader ERP/CRM/HRM platform . The gap versus SaaS is polish and integrations—Harvest's accounting sync and Toggl's simplicity remain differentiators—but for billable project work, Kimai closes much of the functional gap at zero license cost.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Toggl Track](https://toggl.com/track/)**  
  Simple, widely adopted time tracking with one-click timers, project/task organization, and reporting. Free plan for up to 5 users; paid tiers add billable rates and team features.

- **[Harvest](https://www.getharvest.com/)**  
  Time tracking with invoicing and accounting integrations (Xero, QuickBooks). Free for one freelancer; paid plans add team reporting and profitability analysis.

- **[Clockify](https://clockify.me/)**  
  Free time tracking for unlimited users with paid tiers adding project budgets, scheduling, and GPS tracking. A common entry point for small teams.

- **[QuickBooks Time](https://quickbooks.intuit.com/time-tracking/)**  
  Time tracking integrated with QuickBooks payroll and accounting; strong for teams already on the Intuit ecosystem.

- **[Hubstaff](https://hubstaff.com/)**  
  Time tracking with activity monitoring, screenshots, and project budgets; designed for remote teams with productivity oversight needs.

- **[Time Doctor](https://www.timedoctor.com/)**  
  Time tracking and productivity monitoring with screenshots, app/URL tracking, and payroll integrations; positioned for distributed teams.

- **[Everhour](https://everhour.com/)**  
  Time tracking embedded directly inside project management tools (Asana, Trello, Jira, Basecamp); budgets and reports sync with the tools teams already use.

- **[Replicon](https://www.replicon.com/)**  
  Enterprise time tracking with project costing, billing, and compliance across 145+ jurisdictions; suited for services firms with complex billing requirements.

- **[Paymo](https://www.paymoapp.com/)**  
  All-in-one work management with time tracking, project planning, and invoicing; positioned for small agencies and freelancers.

## Open-Source GitHub Projects

- **[Kimai](https://github.com/kimai/kimai)**  
  The most established open-source project time tracker (AGPL-3.0, PHP, **5,191 GitHub stars**, active development) . Tracks time against a hierarchy of customers, projects, and activities; generates invoices from recorded hours with configurable templates (PDF/DOCX); supports budgets, rates, roles, permissions, and a time-clock punch mode . Authentication via LDAP/SAML, JSON API, and a plugin marketplace for extensions . Self-hosted with Docker or use Kimai Cloud. **Best for**: agencies, freelancers, and teams that need billable hours → invoices without per-user SaaS fees.

- **[Solidtime](https://www.solidtime.io/)**  
  Modern open-source time tracking with a **native desktop app** (macOS, Windows, Linux) that automatically tracks activity in the background, detects idle time, and rebuilds a day from real activity—all locally on your machine . The desktop app pairs with a solidtime account (self-hosted or cloud). Free and open source; the Mini-Tracker keeps the current timer one glance away . **Best for**: teams wanting automatic activity capture with a polished native app, not just a browser timer.

- **[Traggo](https://github.com/traggo/server)**  
  Tag-based time tracking (GPL-3.0, Go, v0.8.3). **No tasks—only tagged time spans**. Add `project:` or `type:` tags to categorize entries however you like, with customizable dashboards, calendar views, and a sleek web UI . Self-hosted only; full data control . **Best for**: teams that find rigid project hierarchies constraining and prefer flexible, tag-driven categorization.

- **[Ever Gauzy](https://github.com/ever-co/ever-gauzy)**  
  Open-source business management platform (AGPL-3.0) unifying time tracking with project management, invoicing, CRM, and HR . Features time logs, timesheets, activity monitoring, and screenshots; offers an Electron desktop timer with offline sync, REST/GraphQL APIs, and multi-tenant support . Self-hosted via Docker; requires PostgreSQL and Node.js . **Best for**: organizations wanting time tracking embedded in a full ERP/HRM platform rather than a standalone tool.

### Additional Strong Open-Source Options

- **ActivityWatch** — Privacy-focused **automatic activity tracker** (MPL-2.0, 19k GitHub stars) that records active applications, window titles, and browser tabs locally on your machine. Not a billable-hours timesheet tool—it helps you discover where time went, not invoice clients for it . **Best for**: personal productivity insight, not project billing.
- **Timewarrior** — Command-line time tracking with stopwatch, tags, and report extensions (MIT, 1.7k stars). Often paired with Taskwarrior. **Best for**: developers who live in the terminal; lacks billable rates, team roles, and invoicing .

**Frameworks for building custom systems**: For **billable project work with invoicing**, **Kimai** is the default open-source choice—customers, projects, activities, budgets, rates, and invoice generation in one self-hosted package . For **automatic activity capture with a native desktop app**, **Solidtime** offers background tracking and idle detection without cloud dependency for raw activity data . For **flexible tag-based categorization**, **Traggo** avoids project hierarchies entirely . For **time tracking within a broader business platform**, **Ever Gauzy** integrates timesheets with CRM, HR, and invoicing . **ActivityWatch** complements these for personal productivity analysis, not billing.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Project time tracking vs. automatic activity tracking**: Kimai, Solidtime, Traggo, and Ever Gauzy are **timesheet platforms** for recording billable or project hours. ActivityWatch is an **automatic activity recorder** for personal insight—it does not generate invoices or track billable rates . These serve different purposes.
- **Self-hosting requires operational ownership**: Server management, backups, security patching, and database maintenance are your responsibility. Kimai and Ever Gauzy require a web server and database; Solidtime requires pairing with a solidtime account (self-hosted or cloud) .
- **Feature gaps vary**: Kimai covers invoicing and budgets but lacks native accounting sync (Harvest connects to Xero/QuickBooks) . Traggo is tag-based without project hierarchies—flexible but unconventional for teams expecting customer/project structures .
- **Licensing varies**: Kimai is AGPL-3.0 , Solidtime is open source , Traggo is GPL-3.0 , Ever Gauzy is AGPL-3.0 , ActivityWatch is MPL-2.0 , Timewarrior is MIT . AGPL may have implications for hosted service distribution.

---

**Made for agency owners, freelancers, project managers, and developers evaluating project time tracking infrastructure.**  
Let's make billable time tracking more open, invoice-ready, and operationally honest.
