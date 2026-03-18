# AGENTS.md

## Project Overview
This repo contains the MVP of Feynman Reading Assistant.

Goal of v1:
- Capture selected text from web pages / PDFs
- Turn excerpts into structured concept cards
- Generate Feynman-style simple explanations in Chinese
- Export cards as Markdown

This is NOT a general-purpose AI chat app.
This is NOT a full knowledge management platform.

---

## Product Scope (Strict)
In v1, focus only on the main flow:
1. user selects text
2. save excerpt
3. generate concept card
4. optionally generate Feynman explanation
5. export to Markdown

Do not expand scope unless explicitly asked.
Do not add unrelated features such as:
- team collaboration
- cloud sync
- mobile app
- office deep integration
- multi-document graph system
- generic chat interface

---

## Engineering Principles
- Prefer minimal, local, reversible changes.
- Keep architecture simple.
- Avoid premature abstraction.
- Respect data contracts.
- Strong typing is required for shared entities.
- UI should stay lightweight and utilitarian.

---

## Shared Core Entities
The following entities are central and must stay consistent across extension and backend:
- Document
- Excerpt
- ConceptCard

If you change their fields:
- update shared types
- update schemas
- update export logic
- update tests or manual test cases

---

## AI Usage Rules
AI is expensive and must be layered.

Use lower-cost model logic for:
- concept extraction
- field filling
- definition/application/relation extraction

Use higher-quality model logic only for:
- Feynman-style explanation
- misconception clarification
- beginner-friendly re-explanation

Never redesign the product into “AI on every click”.
Never re-send full document content unless explicitly required.
Prefer structured intermediate data over repeated full-context prompting.

---

## Frontend Boundaries
The extension should handle:
- selection capture
- local storage
- card display/editing
- export triggering

The extension should NOT contain:
- raw provider-specific AI logic
- large embedded prompt definitions unless explicitly needed

---

## Backend Boundaries
Backend should stay minimal.
Responsibilities:
- AI calls
- schema validation
- prompt execution
- logging basic usage/cost metadata

Do not turn backend into a large platform service in v1.

---

## Export Rules
Markdown export is part of the MVP.
Any feature that changes card fields must consider export impact.
Do not break Markdown export structure without updating templates.

---

## Task Execution Rules for Agents
Before coding:
1. restate the goal
2. identify touched files/modules
3. propose the smallest viable implementation
4. mention risks or assumptions

After coding:
1. summarize what changed
2. explain how to manually test it
3. note remaining limitations

Do not silently broaden scope.
Do not refactor unrelated modules just because it seems cleaner.

---

## Quality Bar
A change is only “done” if:
- it supports the MVP main flow
- it does not break existing storage/data contracts
- it is manually testable
- it keeps the repo understandable for future iteration

---

## Current Priority Order
Priority 1:
- excerpt capture
- local persistence
- concept card CRUD

Priority 2:
- structured AI extraction
- Feynman explanation

Priority 3:
- Markdown export polish
- light metrics/logging

Anything outside this priority order requires explicit justification.
