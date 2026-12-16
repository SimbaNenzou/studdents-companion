# Students Companion

**The offline AI tutor for Zimbabwean O-Level (ZIMSEC) students.**

A free, offline AI-assisted learning platform for Zimbabwean secondary school students. Runs a compact language model (Qwen2.5-0.5B-Instruct, ~350 MB) on the student's own Android phone or Windows laptop — no internet, no cloud, no account, no ads.

> **Live site:** https://yourusername.github.io/students-companion
> **Download APK:** [latest release](https://github.com/yourusername/students-companion/releases/latest)

---

## What it does

- **Six O-Level subjects** — Mathematics, English, History, Geography, Social Sciences, Science — with difficulty-tagged question banks, hints, explanations and learning objectives.
- **Grades answers locally** — multiple-choice answers are checked in code against the shuffled option order. Never by the model.
- **Adapts to each learner** — a per-topic difficulty engine picks the right challenge; questions a student reliably misses or always gets right are automatically retired.
- **Spaced repetition** — a per-topic review schedule (simplified SM-2) with a dashboard reminder.
- **Step-by-step scaffolding** — hard questions broken into guided sub-steps derived from the question's own explanation.
- **Ask the tutor** — open-ended questions answered by the local model, grounded in the current topic's syllabus notes.
- **Gamification** — XP, levels, streaks, badges and daily missions.
- **Accessibility** — text-to-speech, on-screen captions, and Easy Reading mode.
- **Teacher dashboard** — LAN sync, at-risk flags, class heatmap, CSV and printable HTML report cards. No cloud.

## How it works — the routing layer

A 0.5B model is not smart enough to be trusted with anything that can be answered correctly without it. `AIManager` is a routing layer that chooses the cheapest correct answer:

1. **Multiple-choice grading** — checked in code, locally, against the served option order.
2. **Exact arithmetic** — `Expression.evaluate()` for "what is 12 × 7?" style queries.
3. **Local encyclopedia** — bundled JSON of countries, capitals, dates, definitions.
4. **Syllabus grounding** — if a tutor question matches the current topic's keywords/objectives closely, answer instantly from the syllabus.
5. **Hint resolution** — from the question bank, with any trailing "= answer" step stripped.
6. **The language model** — only for genuinely open-ended questions, grounded in the topic's syllabus notes, with the model's own system instructions stripped before display.

Most in-session interactions complete in **under 50 ms** without invoking the model at all.

## Architecture

| Layer | Technology |
|---|---|
| Engine | Godot 4 (GDScript) |
| Language model | Qwen2.5-0.5B-Instruct, GGUF Q2_K (~350 MB) |
| Inference | `llama.cpp` `llama-server` on `127.0.0.1:8080` |
| Curriculum | Subject JSON files (ZIMSEC codes: English 4005, Geography 4022, History 4044, plus Math, Social Sciences, Science) |
| Persistence | JSON profiles in `user://` |
| Sync | LAN discovery + 6-digit pairing code + IP fallback; last-writer-wins merge with timestamp guard |
| Accessibility | Platform TTS, captions, easy-reading mode |

## Download

- **Android APK** — [latest release](https://github.com/yourusername/students-companion/releases/latest) (~500 MB, Android 8+, 2 GB RAM)
- **Windows** — desktop builds in [releases](https://github.com/yourusername/students-companion/releases)

Android users: enable "Install from unknown sources" when prompted — the APK is not on the Play Store yet.

## For teachers

A teacher account on the same device — or reachable over the school's local Wi-Fi — receives every student's marks, flags at-risk learners, shows a class-wide topic heatmap, and exports CSV and printable HTML report cards.

- LAN discovery (6-second scan), 6-digit pairing code, or manual IP:port
- Last-writer-wins merge with a timestamp guard
- At-risk flags: accuracy < 50% over 10+ questions; review overdue; inactive 7+ days; weak BKT topics
- Teacher accounts use salted SHA-256 password hashing

## Status

- Working prototype: ✅
- Pilot schools: **looking** — email [nenzousimba@gmail.com](mailto:nenzousimba@gmail.com)
- Ministry white paper: available on request

## Known issues

- History question bank (`history.json`) — verify the file parses; a truncated file causes History to silently fall back to Math questions at runtime.
- Encyclopedia path — `ai_manager.gd` loads `res://data/encyclopedia.json`; confirm the file exists at that path.
- Duplicate llama-server launchers — `server_manager.gd` is the maintained one; `LLamaServer.gd` is legacy.
- Splash screen waits for `/root/Llama` with no timeout — add a guard before shipping.

## Credits

Built by **Simbarashe Nenzou** / Drew76 Productions.

- [Godot Engine](https://godotengine.org) — MIT
- [llama.cpp](https://github.com/ggerganov/llama.cpp) — MIT
- [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) — Apache 2.0
- ZIMSEC syllabus documents — used for educational purposes

## License

_(Choose: MIT for the code if you're comfortable open-sourcing; or "All rights reserved — contact for licensing" if you want to keep it closed for now.)_