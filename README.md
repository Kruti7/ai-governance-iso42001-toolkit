# AI Governance Readiness Toolkit (ISO/IEC 42001)

A tool that assesses an organization's AI systems against the ISO/IEC 42001 AI
Management System standard, identifies compliance gaps, and generates a
prioritized remediation roadmap — with an LLM-assisted layer that reviews
policy evidence automatically.

## Why this project exists

ISO/IEC 42001 is becoming a required standard in enterprise AI procurement and
governance programs in 2026. Most organizations lack the internal tooling to
assess their AI systems against it systematically. This project builds that
tooling from scratch, end to end — from clause data modeling through to a
deployed, usable web app.

## Status

🚧 In progress — built incrementally, with a task log documenting each stage.
See `docs/task-log/` for a report after every completed task.

## Project structure

```
ai-governance-iso42001-toolkit/
├── README.md
├── PROJECT_CHARTER.md
├── requirements.txt
├── src/            # application code
├── data/           # ISO 42001 clause data, sample AI system profiles
├── docs/           # task reports, architecture notes
└── tests/          # test scripts
```

## Roadmap

- [x] Phase 0 — Project setup & charter
- [ ] Phase 1 — ISO 42001 clause knowledge base
- [ ] Phase 2 — AI system profile intake
- [ ] Phase 3 — Rule-based gap assessment engine
- [ ] Phase 4 — LLM-assisted evidence reviewer
- [ ] Phase 5 — Remediation report generator
- [ ] Phase 6 — Dashboard UI (Streamlit)
- [ ] Phase 7 — Deployment

## Tech stack

Python · Pandas · Anthropic API (Claude) · Streamlit · GitHub Actions
