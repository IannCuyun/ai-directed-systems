# AI-Directed Systems

Writeups of the systems I run on my homelab by directing Claude Code as an engineering agent, on the same infrastructure documented in [homelab-docs](https://github.com/IannCuyun/homelab-docs).

To be clear up front: I don't write this code solo. I own the architecture, the requirements, the operational constraints, the testing against real use, and the consequences when something breaks, and Claude Code writes most of the implementation under my direction. I document it exactly that way because operating AI agents against real infrastructure, with real uptime expectations and real data, is the skill these writeups demonstrate.

The applications run privately on my homelab, so this repo holds architecture writeups and design decisions rather than deployable source.

---

## 1. Lumen — self-hosted certification study app

A Python/Flask web app I use daily to study for my CompTIA certifications. It runs in its own container on the homelab and I reach it from any of my devices over the mesh VPN.

What it does, all live and in daily use:
- chat tutoring constrained to one selected unit of the syllabus at a time, so answers stay on topic instead of wandering across the whole exam
- a practice-exam engine that can draw its question pool from a single exam domain (for example, only "Threats, Vulnerabilities & Mitigations") for targeted drilling
- adaptive exam length, where the exam shortens or extends based on demonstrated performance instead of running a fixed count
- per-domain performance reports after each exam, so I can see exactly where the weak spots are
- a rationale timing toggle: explanations shown per-question in study mode, or withheld until the end in exam-simulation mode
- a separate lightweight mobile companion serving a resume-where-you-left-off card and a five-question weak-spot drill for spare moments away from the desk

Two design decisions I would defend: the mobile companion is a second small app instead of a responsive view of the main one, because a 30-second phone drill and a full desktop exam session are different enough that sharing a UI compromised both. And the question engine and the tutor share curriculum data but not conversation state, so exam sessions stay clean of chat context.

## 2. Job-search pipeline

A multi-agent workflow that runs my job search on a schedule. A discovery agent sweeps job boards every few days using role-specific search terms in a fixed source-priority order. Every hit passes through a rules-based qualification filter: location and commute limits, schedule constraints, role type, experience level, and a hard requirement that the posting is verified live by rendering the page directly. I added that last gate after building three application packages against postings that turned out to be dead.

Qualified leads are ranked by an explicit priority hierarchy (shift type and on-site/remote dominate; fit score only breaks ties) and written into a single markdown tracker that is the sole source of truth for application status. Package generation (tailored resume, cover letter, conversion to DOCX/PDF) is agent-driven, but submission stays human. The system never applies on its own.

Two things I got wrong first and designed out: status used to live in folder names, which caused real confusion, so now it lives only in the tracker file. And personal constraints are encoded as hard gates rather than scores, because a posting that fails a gate should never reach my review queue at all. Notifications are capped at one alert per sweep, for high-priority finds only, because an automation that spams me is one I stop reading.

## 3. Two agents, one shared memory

A desktop Claude Code instance for deep work and an always-on home-server agent I reach from my phone through a Telegram gateway, operating as one system over a shared memory store. Both machines hold a synchronized copy of a file-based memory and operating contract: curated doctrine files, an indexed memory of durable facts, and a catalog of skill and agent definitions the assistants boot from. Sync is bidirectional every five minutes, newest wins, so a note captured from my phone is available to the desktop agent minutes later. The division of labor is explicit: the server agent handles lightweight capture and quick queries, and anything requiring deep reasoning gets delegated to the desktop.

The lessons here cost me something. The memory is deliberately curated and auditable instead of an append-only log, because the agents have to boot from something trustworthy. And an early version included a task bridge that could execute queued commands on the desktop; a stale queued task re-executed on every boot and shut the machine down in a loop. I deleted the bridge and replaced it with a stateless, single-purpose push channel whose key is pinned to exactly one allowed action. Working through why that happened taught me more about least privilege than any course I've taken.

---

## Why this repo exists

I'm an infrastructure technician (CompTIA A+, Network+; Server+ and Security+ in progress) who treats AI agents as production tooling. These systems run every day, they've broken in instructive ways, and they've been redesigned after the breaks. If you're evaluating whether I can operate agentic systems responsibly against real infrastructure, this is the evidence.

**Contact:** [LinkedIn](https://www.linkedin.com/in/iann-cuyun/) · iann.cuyun@pm.me
