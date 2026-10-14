# AGENTS.md

Workspace-wide rules (commits, security, plan-before-code, approval gates) live in `/Applications/Development/Projects/AGENTS.md`; this file only adds what is specific to this project.

## Project Overview

A twelve-lesson AI governance course for the IAPP AIGP exam, against Body of Knowledge v2.1. It is an **unofficial study aid, not affiliated with, endorsed by, or approved by IAPP**. Keep that disclaimer (top of `README.md`) in force; do not reproduce IAPP text.

## Development Commands

None. There is no build step or package manifest. Open `index.html` in a browser.

## Architecture

- `index.html`: course landing page.
- `aigp-certification/lsn-*.html`: the 12 lessons. Each is self-contained (inline CSS and inline SVG, no external scripts, styles, fonts, or images).
- `aigp-certification/meta.json`: EngramQuest course metadata (progress flags ship as `false`).
- `aigp-certification/review/`: flashcards (`question :: answer`, one per line) and a hints JSON.
- `aigp-certification/aigp-certification-memory.canvas`: Obsidian JSON Canvas memory map.

## Common Gotchas

- Legal content is a snapshot (README says accurate as of August 2026, e.g. the EU AI Act Annex III date change in Lesson 5). Verify against primary sources before changing legal claims.
- The folder name `aigp-certification` is the course slug the Obsidian plugin expects; do not rename it.
- Canvas file-node links are vault-relative and only resolve after import into a vault.
- Cite external sources as outbound hyperlinks; do not copy third-party prose.
