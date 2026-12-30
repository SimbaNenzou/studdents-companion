# Studdents Companion

**The offline AI learning and reference platform for Zimbabwean O-Level (ZIMSEC) students — and an offline reference companion for teachers, parents and adult learners.**

**Intelligence without the internet.**

Studdents Companion runs a compact on-device language model (`Qwen2.5-0.5B-Instruct`, GGUF Q2_K, ~350 MB) on school-owned Windows computers and Android tablets via `llama.cpp` — with **no internet connection, no cloud service, no online account, and no personal student phones required**.

Designed for Zimbabwean schools where personal mobile phones are restricted during school hours, Studdents Companion deploys through existing computer laboratories, school-owned tablets, shared learning stations, and teacher laptops. Home use on a personal device is optional and never a condition of school participation.

> **Live site & demo:** https://studdentscompanion.web.app/  
> **GitHub:** https://github.com/SimbaNenzou/studdents-companion  
> **Download APK (latest release):** https://github.com/SimbaNenzou/studdents-companion/releases/latest  
> **White paper & pilot enquiries:** nenzousimba@gmail.com

---

## Visual proof

The live site includes a short screen-recorded demo (`demo.mp4`) showing:
- ZIMSEC-aligned multiple-choice session on a school PC/tablet
- Deterministic local grading (incorrect-answer feedback explaining *potential bias* without invoking the model)
- Student dashboard (accuracy, XP, level, streak, LAN sync controls)
- Teacher dashboard with live local sync server (`192.168.100.85:8080`), 6-digit pairing code (`715241`), class averages, and weak-topic flags

---

## What it does

- **Six O-Level subjects:** Mathematics (4004), English (4005), Geography (4022), History (4044), Social Sciences, Science (including Combined Science 4003 content mapping where applicable).
- **Grades answers locally in code:** multiple-choice answers are checked against verified answer mappings, accounting for shuffled option order. The language model never marks MCQs.
- **Deterministic intelligence routing:** exact arithmetic (local expression evaluator), bundled JSON encyclopedia lookups, syllabus grounding, and question-bank hints are resolved locally in **under 50 ms** without invoking the model.
- **Selective local AI tutoring:** open-ended natural-language explanations use `Qwen2.5-0.5B-Instruct` via `llama.cpp`, grounded in current topic syllabus notes (RAG), with system instructions stripped before display.
- **Adaptive learning:** per-topic difficulty adjustment, Bayesian Knowledge Tracing (BKT), SM-2-lite spaced repetition, and automatic retirement of repeatedly mastered or persistently missed questions.
- **Step-by-step scaffolding:** guided sub-steps derived from the question's own explanation and hint.
- **Gamification & engagement:** XP, levels, streaks, badges, daily missions, visual progress.
- **Accessibility:** login-screen toggles for text-to-speech, on-screen captions, and Easy Reading mode (larger/clearer text).
- **Teacher dashboard over LAN:** discovery, IP:port, or 6-digit pairing code; class accuracy, subject/topic mastery tree, weak-topic and at-risk flags, CSV export, printable HTML report cards, backup/restore — no cloud.
- **Offline reference companion:** supported facts, capitals, currencies, dates, definitions, calculations, and syllabus material for teachers, parents, adult learners, and community centres.
- **Privacy by design:** no online account, no cloud registration, no ads, no analytics SDK; profiles stored locally in app-private storage (`user://`).

---

## How it works — the routing layer

A 0.5B model is not reliable enough to be trusted with tasks that can be answered correctly without it. `AIManager` chooses the cheapest correct answer first:

1. **Multiple-choice grading** — checked in local code against the served (shuffled) option order.
2. **Exact arithmetic** — local expression evaluator for queries such as `12 × 7`.
3. **Local encyclopedia** — bundled JSON facts with longest-key-first matching.
4. **Syllabus grounding** — current topic learning objectives, keywords, and related material.
5. **Hint resolution** — from the question bank, with answer-revealing steps stripped.
6. **Language model** — only for genuinely open-ended tutoring, grounded in the topic's syllabus notes.

Most in-session interactions complete in **under 50 ms** without invoking the model at all. Open-ended AI answers remain probabilistic and are subject to teacher oversight.

---

## Architecture

| Layer | Technology |
|---|---|
| Engine | Godot 4 (GDScript) |
| Language model | Qwen2.5-0.5B-Instruct, GGUF Q2_K (~350 MB) |
| Inference | `llama.cpp` `llama-server` on `127.0.0.1:8080` |
| Curriculum | Structured JSON files (ZIMSEC codes: Math 4004, English 4005, Geography 4022, History 4044, plus Social Sciences & Science mapping) |
| Persistence | Application-private local storage (`user://`) |
| Sync | School LAN only: discovery, manual IP:port, or 6-digit pairing code; last-writer-wins merge with timestamp guard |
| Accessibility | Platform TTS, captions, Easy Reading mode |
| Target bundle | ~500 MB (engine + model + content; verify release build) |

**Local inference notes:**
- **Android:** unpacks `llama-server` and model into `user://`, sets executable permissions, starts local server, and waits for readiness before login.
- **Windows:** local inference service is started by the desktop launcher; packaged launcher and startup validation are pre-pilot tasks.
- No GPU required.

---

## School-managed deployment (no student phones required)

Because many Zimbabwean schools restrict or prohibit personal cellular phones during school hours, Studdents Companion is designed for institution-owned equipment and operates within each school's technology policy and **Section 7 of the Education (General) Regulations, 2025 (S.I. 13 of 2025)**.

**Four institutional models:**
1. **Existing school computer laboratories** — install on school Windows PCs; learners rotate through supervised periods.
2. **School-owned Android tablet libraries** — Wi-Fi-only tablets issued and collected by teachers; optional kiosk/dedicated-device mode.
3. **Shared learning stations** — rotation between app practice, teacher explanation, and written revision; printable practice packs extend learning beyond device time.
4. **Supervised after-school / boarding programmes** — approved school devices during evening prep.

**Optional home use:** permitted where families allow; never a condition for school participation. A learner must not be disadvantaged for not owning a smartphone.

---

## Download and hardware targets

- **Android APK:** [latest release](https://github.com/SimbaNenzou/studdents-companion/releases/latest) (~500 MB bundle)
  - Preferred: **4 GB RAM+**, 64-bit processor, security-supported Android, adequate free storage.
  - **2 GB RAM:** experimental candidates only after performance testing.
- **Windows:** desktop builds in [releases](https://github.com/SimbaNenzou/studdents-companion/releases)
  - Preferred: Intel Core i5-class+, **8 GB RAM+**, supported Windows 10/11 (Enterprise LTSC preferred), adequate storage.
- Android users: enable "Install from unknown sources" when prompted — not yet on Play Store.
- **Internet requirement:** none after installation and content loading for normal learning operations.

---

## For teachers and schools

The teacher dashboard runs on the school's computer and collects learner profiles over local Wi-Fi — no internet needed.

- **Sync options:** Find Teachers LAN discovery, manual IP:port (e.g. `192.168.100.85:8080`), or 6-digit pairing code (e.g. `715241`)
- **Merge safety:** last-writer-wins with timestamp guard; stale snapshots cannot roll marks backward; replays are idempotent
- **At-risk indicators:** accuracy < 50% over 10+ questions; overdue spaced-repetition review; inactivity 7+ days; weak BKT topics (prompts for teacher investigation, not automatic decisions)
- **Reports:** CSV export, printable HTML report cards, class data backup/restore
- **Security:** local-network authentication/encryption required; local Wi-Fi is not assumed secure merely because it is offline. Teacher password hashing currently uses salted SHA-256; migration to Argon2id is planned before production.

---

## Status and pilot

- **Working development build:** ✅ Android and Windows development builds; live student and teacher dashboards demonstrated
- **Pilot status:** seeking **5–10 feasibility schools** across different infrastructure levels and device policies, leading toward a proposed **50-school controlled pilot** (~10,000 learners, six months)
- **White paper / Ministry briefing:** available on request — nenzousimba@gmail.com
- **Contact:** Simbarashe Nenzou · Drew76 Productions · 0773625668

---

## Policy & compliance alignment

- **Education (General) Regulations, 2025 (S.I. 13 of 2025), Section 7** — school technology infrastructure, policies, supervision, and designated monitoring staff
- **Cyber and Data Protection Act [Chapter 12:07]** and **S.I. 155 of 2024** — local storage, parental/guardian consent framework, data minimisation, DPIAs, child-safety provisions
- **MoPSE ICT Strategy 2025–2030** — digital resources, technical infrastructure, capacity building, sustainability, innovation
- **Zimbabwe National AI Strategy 2026–2030** and **National AI Charter (Cabinet approved Nov 2026)** — human-centric, transparent, accountable AI in education
- **2024 POTRAZ/RCZ DigComp study:** 117 of 124 surveyed schools (94.4%, specific to that sample) reported inadequate ICT equipment

No endorsement, approval, or certification by the Ministry of Primary and Secondary Education or ZIMSEC is implied.

---

## Known engineering issues and pre-pilot remediation

Maintained transparently for technical reviewers:

- **History question bank (`history.json`) integrity** — truncated JSON causes silent fallback to another subject's questions. *Remediation:* build-time schema validation + startup integrity check reporting subject-load failures.
- **Encyclopedia file path alignment** — code loads `res://data/encyclopedia.json`; confirm distributed data matches. *Remediation:* align path and add startup presence check.
- **Duplicate inference-server launchers** — `server_manager.gd` is the maintained launcher; `LLamaServer.gd` is legacy. *Remediation:* remove legacy script and document Android/Windows startup paths.
- **Splash-screen model-load timeout** — startup waits for `/root/Llama` with no timeout. *Remediation:* add timeout and friendly error path.
- **In-app help text** — describes an earlier cloud-sync/dashboard design. *Remediation:* update to match current LAN sync and dashboard.
- **Teacher password hashing** — salted SHA-256 currently; migrate to Argon2id (or equivalent) before institutional deployment.
- **Shared-device profile switching / School Mode** — local profiles exist, but supervised class-roster switching is proposed School Mode work requiring validation.
- **Standalone reference mode** — a general-reference mode without a student profile is proposed as an enhancement.
- **Common factual encyclopedia coverage** — add priority entries (e.g., `Timbuktu → Mali`) so common factual queries route deterministically instead of invoking the 0.5B model.

---

## Development and credits

Developed by **Simbarashe Nenzou / Drew76 Productions** (Zimbabwe).

AI-assisted engineering tools — including **DeepSeek AI** and **Ziva (Godot AI agent)** — were used for drafting, debugging, and improving implementation under developer direction. All requirements, architecture decisions, reviews, and testing remain the developer's responsibility.

**Third-party open-source components:**
- [Godot Engine](https://godotengine.org) — MIT
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — MIT
- [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) — Apache 2.0 (retain licence notices for distributed model files)
- ZIMSEC syllabus references — used for educational alignment; third-party examination materials must not be reproduced without permission.

---

## Licence

The Studdents Companion application code and original content are the intellectual property of Drew76 Productions. All rights reserved unless a separate written licence or institutional agreement is agreed. Open-source components remain subject to their respective upstream licences.

For institutional licensing, pilot participation, or white paper requests, contact **nenzousimba@gmail.com**.
