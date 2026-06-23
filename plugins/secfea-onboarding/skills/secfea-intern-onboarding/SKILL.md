---
name: secfea-intern-onboarding
description: Intern onboarding guide for the Security Features Team (SecFea) at Salesforce/Tableau, run by Wendy Wei. Use when an intern or new member asks how to get started, what tools to set up, who the team is, how work is done, or what to do on their first days.
argument-hint: '[day1 | week1 | tools | team | process | checklist]'
allowed-tools: [Read, Bash, mcp__plugin_search_search__search, mcp__plugin_slack_slack__slack_search_messages, mcp__plugin_slack_slack__slack_read_thread]
---

# Security Features Team — Intern Onboarding

Welcome to the **Security Features Team (SecFea)** at Salesforce/Tableau! This guide will orient you quickly so you can contribute from day one.

---

## Who We Are

| Role | Name |
|------|------|
| **Manager** | Wendy Wei |
| **PM** | Fatima Calcuttawala |
| **Dev** | Jason Liu, Nick Denney, Yang Li, Vidit Desai, Xiaoxi Fu, Sushma Sreedharan |

**Team email aliases:**
- `secfeat@tableau.com`
- `tableau-ce-secfeat@salesforce.com`

**Confluence home:** https://confluence.internal.salesforce.com/spaces/tbludevsys/pages/571543418/Security+Features+Team

---

## Team Mission

We develop implementations and interfaces to **fundamental security functions** in Tableau's software and service infrastructure. Current focus areas:

- **Private Connect** — secure network connectivity for Tableau Online
- **Key Management (CMEK)** — customer-managed encryption keys
- **Secure Communications** — TLS/SMTP hardening
- **Secure Storage** — no cleartext secrets in config
- **Credential Management** — vaulting and lifecycle management

---

## Day 1 Checklist

- [ ] Meet Wendy Wei (manager) and your assigned mentor
- [ ] Join the [Security Features Team Confluence page](https://confluence.internal.salesforce.com/spaces/tbludevsys/pages/571543418/Security+Features+Team)
- [ ] Join the **Slack channels** listed below
- [ ] Read the [Work Agreement](https://confluence.internal.salesforce.com/spaces/tbludevsys/pages/1171569445/Security+Features+Team+Work+Agreement)
- [ ] Get added to GUS — confirm your GUS login at https://gus.lightning.force.com
- [ ] Get access to TFS (ask your mentor or manager)
- [ ] Set up VPN if working remotely
- [ ] Complete Salesforce mandatory training (check Astro's Course Tracker)
- [ ] Say hi to the team in `#tab-dev-secfea` on Slack

---

## Week 1 Checklist

- [ ] Read the full [Security Features Team Work Agreement](https://confluence.internal.salesforce.com/spaces/tbludevsys/pages/1171569445/Security+Features+Team+Work+Agreement) — covers sprint process, on-call, definition of done
- [ ] Attend standup (daily, status posted in `#tab-dev-secfea`)
- [ ] Shadow a sprint planning or grooming session
- [ ] Review the current sprint backlog in TFS with your mentor
- [ ] Read at least one feature spec from Confluence to understand the codebase
- [ ] Get a dev environment set up — ask in `#tab-help-coresvcs-secfeat` if stuck
- [ ] Schedule 1:1s with each team member in your first two weeks
- [ ] Browse the broader [Security Onboarding Site](https://sites.google.com/salesforce.com/securitynewhireguide/home)

---

## Slack Channels

| Channel | Purpose |
|---------|---------|
| `#tab-dev-secfea` | Team standup and daily comms — **post your daily status here** |
| `#tab-help-coresvcs-secfeat` | External requests to the SecFea team |
| `#sit-full-org` | All of Security Integration Team (private — ask to be added) |
| `#sit-public-full-org` | Public-facing SIT channel |
| `#all-security` | Broader Security org announcements |
| `#ctro-all` | All of Chief Trust Officer org |

---

## Tools & Platforms

| Tool | What it's for | Access |
|------|--------------|--------|
| **TFS** | Sprint stories, defects, backlogs | Request via Concierge or ask manager |
| **GUS** | Work items (used by some teams) | https://gus.lightning.force.com |
| **Confluence** | Team wiki, design specs, test plans | https://confluence.internal.salesforce.com/display/tbludevsys |
| **Quip** | Team docs, meeting notes | https://salesforce.quip.com |
| **Okta** | SSO — start all access here | https://salesforce.okta.com |
| **PagerDuty** | On-call alerts | Ask manager for access |
| **GRC Dashboard** | Security compliance issue tracking | https://securityorg.force.com |
| **Slack** | Team comms | salesforce-internal.slack.com |

---

## How We Work (Sprint Process)

**Sprint cadence:** Sprints start on **Wednesday** and end on **Tuesday**.

### Point System
- **1 point = 4 hours** of work
- Stories > 6 points should be broken down
- Each person is capped at **12 points per sprint** (8 points of buffer for meetings, random tasks)
- On-call engineers have reduced caps

### Story Lifecycle
`Requested → Accepted → Resolved → Done`

A story is **Done** when:
1. All acceptance criteria are met
2. Code reviewed and signed off by **2 members** and committed
3. Unit tests written and committed
4. Required docs published to wiki
5. Code deployed to the specified environment

### Feature Lifecycle
Design Spec → Implementation Stories → Test Plan → Prune Session → Ship → Brown Bag / Docs → "Feature Landed" email from PM

### On-Call
On-call priority order: **Production pods → vNext/stage → CD/test → code review requests → questions**
- Respond promptly to PagerDuty pages
- A P1 for on-call is a P1 for the whole team

---

## Coding Practices

- Use `Optional<T>` when a method may return "no answer" — makes the contract explicit to callers
- Annotate method parameters with `@NotNull` or `@Nullable`
- All non-trivial work requires a design spec
- Stories > 3 points in cloud-enable work require a spec
- If a story runs longer than estimated, **raise the flag at standup** — never silently swallow the cost

---

## Key Confluence Resources

- [Team Home](https://confluence.internal.salesforce.com/spaces/tbludevsys/pages/571543418/Security+Features+Team) — mission, members, features list
- [Work Agreement](https://confluence.internal.salesforce.com/spaces/tbludevsys/pages/1171569445/Security+Features+Team+Work+Agreement) — full sprint/on-call/coding norms
- [SIT New Hire & Intern Onboarding](https://confluence.internal.salesforce.com/spaces/SECURITY/pages/477072417/New+Hire+and+Intern+Onboarding-+Security+Integration+Team+SIT) — broader Security Integration Team onboarding
- [Security Onboarding Site](https://sites.google.com/salesforce.com/securitynewhireguide/home) — org structure, tools, Slack channels across Security
- [Security Glossary](https://docs.google.com/spreadsheets/d/1IWH3Am6qf3HwIs2AmilE6_DjM71mGc7e5rUo-dXY6Z8/edit#gid=0) — Salesforce terms and definitions
- [GUS Guide for TPMs](https://salesforce.quip.com/eLt6A5CjifbZ) — navigating work items

---

## Team Norms

- We **swarm** on priority stories across sub-team boundaries — pick up stories outside your comfort zone
- Keep no more than **2 stories "In Progress"** at a time
- Update your stories if you go OOO and hand off work
- Communicate openly in Slack — no duplicated effort, no silent drops
- Code review SLA: respond within **1 business day** when on-call

---

## How to Use This Skill

Ask Claude any of these:
- "What should I do on Day 1?"
- "How does the sprint process work?"
- "What Slack channels do I need to join?"
- "Who is on the security features team?"
- "What tools do I need access to?"
- "What's the definition of done for a story?"

Claude will also search Slack (`#tab-dev-secfea`, `#tab-help-coresvcs-secfeat`) and Confluence for the latest updates if your question isn't answered here.

---

## When to Search for More Context

If this skill doesn't answer your question, use the enterprise search tool across `confluence`, `slack`, and `quip` sources, or ask in `#tab-help-coresvcs-secfeat` on Slack — that's the team's public help channel.
