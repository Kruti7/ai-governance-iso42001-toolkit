# Task Report — Phase 0, Task 1: Project Foundation

**Date:** [fill in when you commit this]
**Goal:** Establish the repo skeleton and define what the project is before
writing any application logic.

## What was built
- `README.md` — public-facing overview of the project, its purpose, and roadmap
- `PROJECT_CHARTER.md` — scope, audience, and success criteria for the project
- `requirements.txt` — placeholder for Python dependencies, to be filled in
  as each phase adds tools
- Folder structure: `src/` (code), `data/` (ISO clause + sample data),
  `docs/` (this task log + architecture notes), `tests/` (test scripts)

## Why it matters
Real governance and engineering projects don't start with code — they start
with scope. A project charter forces you to answer: who is this for, what
does "done" look like, and what are we explicitly NOT building. Writing one
here mirrors exactly what a Data Governance Analyst or AI Risk Analyst does
before touching a system.

## Decisions made
- Chose to scope v1 to ISO 42001 only (not multiple frameworks at once) to
  keep the project achievable and clearly explainable in an interview.
- Chose Python + Streamlit + Anthropic API as the core stack — all in
  active industry use for GRC tooling in 2026.

## Next task
Phase 1, Task 1: Build the ISO 42001 clause knowledge base.
