# AI-Directed Systems

Production systems I designed and operate by directing **Claude Code** as an engineering agent — running on the same self-hosted homelab documented in [homelab-docs](https://github.com/IannCuyun/homelab-docs).

**A note on honesty before anything else:** I don't write this code solo. I direct AI-assisted engineering — I own the architecture, the requirements, the operational constraints, the testing against real use, and the consequences when something breaks; Claude Code writes most of the implementation under my direction. I think that division of labor is worth documenting exactly as it is, because operating AI agents against real infrastructure — with real uptime expectations, real data, and real failure modes — is itself the skill these writeups demonstrate.

The applications run privately on my homelab (a Proxmox host with LXC containers, documented in the repo above), so what's here is architecture writeups and design decisions rather than deployable source.

---

## 1. Lumen — self-hosted LLM-powered certification study app

**What it is:** A Python/Flask web app I use daily to study for CompTIA certifications, running in its own container on my homelab and reachable from any of my devices over my mesh VPN.

**Features (all live and in daily use):**
- **Chat tutoring scoped to curriculum units** — the LLM tutor is constrained to one selected unit of the syllabus at a time, so answers stay on-topic instead of wandering across the whole exam domain.
- **Practice-exam engine** with domain-scoped question pools — an exam can draw from a single exam domain (e.g. only "Threats, Vulnerabilities & Mitigations") for targeted drilling.
- **Adaptive exam length** — the exam shortens or extends based on demonstrated performance instead of running a fixed count.
- **Per-domain performance reports** — after each exam, results break down by exam domain to show exactly where the weak spots are.
- **Rationale timing toggle** — explanations for each answer can be shown immediately per-question (study mode) or withheld until the end (exam-simulation mode).
- **Mobile companion app** — a separate lightweight instance serving a resume-where-you-left-off card and a 5-question weak-spot drill, built for studying in spare moments away from the desk.

**Design decisions worth noting:**
- Two separate app instances (main + mobile) rather than responsive views of one app — the mobile use-case (30-second drill) is different enough from the desktop use-case (full exam session) that sharing a UI compromised both.
- The question engine and the tutor share curriculum data but not conversation state — an exam is an assessment, not a chat.

## 2. Autonomous job-search pipeline

**What it is:** A multi-agent workflow that runs my job search unattended, built entirely through Claude Code.

**How it works:**
- A **scheduled discovery agent** sweeps job boards every 3 days using role-specific search terms, in a fixed source-priority order.
- Every hit passes through a **rules-based qualification filter** (location/commute limits, schedule constraints, role type, experience level, and a hard requirement that the posting is verified live by direct page render — cached search results don't count, after three packages were built against postings that turned out to be dead).
- Qualified leads are ranked by an explicit **priority hierarchy** (shift type and remote/on-site dominate; fit score is only a tiebreaker) and written into a **single markdown tracker** that is the sole source of truth for application status.
- Package generation (tailored resume, cover letter, format conversion to DOCX/PDF) is agent-driven but **human-in-the-loop by design** — the system never submits an application on its own.

**Design decisions worth noting:**
- Status lives in one tracker file, never in folder names — folder-name-as-status caused real confusion and got designed out.
- The filter encodes hard personal constraints (e.g. schedule rules) as gates, not scores — a posting that fails a gate is never surfaced, which keeps the human review queue trustworthy.
- Notification policy is near-silent: at most one alert per sweep, only for high-priority finds. An automation that spams gets ignored, which is the same as not existing.

## 3. Two-agent architecture with shared memory

**What it is:** Two AI agents — a desktop Claude Code instance for deep work and an always-on home-server agent reachable from my phone through a Telegram gateway — operating as one system over a shared memory store.

**How it works:**
- Both machines hold a synchronized copy of a **file-based memory and operating contract**: curated doctrine files, an indexed memory of durable facts, and a catalog of skills/agent definitions the assistants boot from.
- Sync is **bidirectional every 5 minutes, newest-wins** — an insight captured from my phone through the server agent is available to the desktop agent minutes later, and vice versa.
- The division of labor is explicit: the always-on agent handles lightweight capture and quick queries; anything requiring deep reasoning is delegated to the desktop instance.

**Design decisions worth noting (learned the hard way):**
- **Curated, auditable memory beats automatic accumulation** — the contract files are deliberately maintained, not an append-only log, so the agents boot from something trustworthy.
- **Standing automations that can execute destructive actions are loaded guns.** An early version included a task bridge that could execute queued commands on the desktop; a stale queued task re-executed on every boot and caused a shutdown loop. The bridge was deleted and replaced with a stateless, single-purpose push channel whose key is pinned to exactly one allowed action. Agent systems need least-privilege the same way any other infrastructure does.
- Notifications are near-silent by policy — the system earns attention instead of demanding it.

---

## Why this repo exists

I'm an infrastructure technician (CompTIA A+, Network+; Server+ and Security+ in progress) who treats AI agents as production tooling. These systems aren't demos — they run every day, they've broken in instructive ways, and they've been redesigned in response. If you're evaluating whether I can operate agentic systems responsibly against real infrastructure: this is the evidence, stated plainly.

**Contact:** [LinkedIn](https://www.linkedin.com/in/iann-cuyun/) · iann.cuyun@pm.me
