# Project Charter — AI Governance Readiness Toolkit

## 1. Purpose
Organizations deploying AI systems need to demonstrate they are governed
responsibly — both to regulators (e.g. under the EU AI Act) and to enterprise
customers who increasingly require ISO/IEC 42001 alignment as a condition of
doing business. Most organizations do not yet have practical tooling to
assess where they stand against this standard.

This project builds a toolkit that:
- Models the ISO/IEC 42001 standard as structured, queryable data
- Accepts a description ("profile") of a real or hypothetical AI system
- Assesses that system against relevant ISO 42001 clauses
- Uses an LLM to review free-text policy evidence and flag gaps
- Produces a clear, prioritized remediation report
- Is deployed as a live, usable web application

## 2. Scope
**In scope:** AI system risk profiling, ISO 42001 clause mapping, gap
assessment logic, LLM-assisted evidence review, report generation, a
Streamlit-based UI, public deployment.

**Out of scope (for v1):** Full multi-standard mapping (e.g. NIST AI RMF,
EU AI Act clause-by-clause mapping), user authentication/multi-tenant
support, integration with live enterprise systems.

## 3. Intended audience / use case
A compliance analyst, data governance analyst, or AI risk professional at an
organization deploying AI systems, who needs a fast first-pass assessment of
where their AI program stands against ISO 42001 before a formal audit.

## 4. Success criteria
- A working, deployed tool that takes a sample AI system profile as input
  and produces a gap report as output
- Clean, documented code with a task log showing the build process
- A public GitHub repo with a clear README suitable for a CV/portfolio

## 5. Constraints
- Built solo, part-time, over an estimated 4–6 week timeline
- Author is new to Python — architecture favors clarity and incremental
  learning over premature optimization
