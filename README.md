# AIGP Exam Prep: AI Governance Professional

> **Unofficial study aid.** This course is independently written and is **not affiliated with, endorsed by, sponsored by, or approved by the International Association of Privacy Professionals (IAPP)**. "IAPP" and "AIGP" are trademarks of the IAPP, used here only to identify the certification this material prepares for. No IAPP text is reproduced in these files. For official study materials, exam registration, and the authoritative Body of Knowledge, go to [iapp.org/certify/aigp](https://iapp.org/certify/aigp/).

A twelve-lesson course covering AI governance for the IAPP AIGP exam, organized against the four domains and thirteen sub-domains of the Body of Knowledge v2.1 (effective 2 February 2026).

The substance is drawn from public instruments — the EU AI Act, the NIST AI Risk Management Framework, ISO/IEC 42001, 22989 and 42005, and the OECD AI Principles — explained in original prose. The lessons reference the BoK's competency labels (I.A, II.C, and so on) so you know which part of the exam you're studying; they do not reproduce IAPP's wording.

Lessons mix factual recall with scenario application, roughly mirroring the exam's own balance.

## Start here

Open **`index.html`** in any browser. No install, no build step, no dependencies.

Each lesson is a single self-contained HTML file with inline styles and inline SVG diagrams — no external scripts, stylesheets, fonts, or images — so it renders identically from a local file, a static host, or a sandboxed iframe.

## The lessons

| # | Lesson | Maps to |
|---|--------|---------|
| 1 | Orientation: How the AIGP Exam Works | Exam format and weighting |
| 2 | What AI Is & Why It Needs Governance; Roles & Org Expectations | I.A + I.B |
| 3 | Building a Governance Program: Policies Across the AI Lifecycle | I.C |
| 4 | How Existing Law Applies to AI | II.A + II.B |
| 5 | AI-Specific Laws: Risk Tiers & Core Requirements | II.C |
| 6 | Global Standards: OECD, NIST AI RMF & ISO 42001/22989/42005 | II.D |
| 7 | Governing AI Design & Build | III.A |
| 8 | Governing Data, Training & Testing | III.B |
| 9 | Governing Release, Monitoring & Maintenance | III.C |
| 10 | Deployment Decisions & Vendor/Impact Assessment | IV.A + IV.B |
| 11 | Governing Deployment & Use | IV.C |
| 12 | Capstone: Scenario Practice & Full Domain Recap | All four domains |

Each lesson ends with a retry-friendly quiz.

## Currency of the legal content

**AI law is actively moving, and this material is a snapshot.** Everything here is accurate as of **August 2026**.

One change worth calling out, because much older material gets it wrong: the EU AI Act's high-risk (Annex III) compliance deadline **moved from 2 August 2026 to 2 December 2027** under the June 2026 Digital Omnibus. Lesson 5 reflects the revised date.

Before relying on any legal statement here, verify it against the primary source. Before sitting the exam, check the Body of Knowledge version in force on your test date — this course is built against v2.1.

## What else is in here

### Flashcards — `aigp-certification/review/`

Fifty-seven cards in `AIGP Exam Prep.md`, weighted toward the densest sub-domains. Two kinds:

- **Precise discrimination** — the confusable sets the exam likes to test: audits vs. red-teaming vs. threat-modeling vs. security testing; model drift vs. data drift; ISO 22989 vs. 42001 vs. 42005; deactivate vs. localize.
- **Scenario application** — a situation, and what a governance professional should do about it.

The format is `question :: answer`, one card per line, which [Obsidian_to_Anki](https://github.com/Pseudonium/Obsidian_to_Anki) imports directly. Without that plugin it still reads fine as plain Markdown.

`AIGP Exam Prep.json` holds three escalating hints per card and is consumed by the EngramQuest review UI.

### Memory map — `aigp-certification-memory.canvas`

A 50-node [JSON Canvas](https://jsoncanvas.org/) laying out the four domains as a spine (I → II → III → IV) with nested lesson clusters. It renders in Obsidian. Its file-node links are vault-relative, so they resolve once the course folder is imported (below) — not when browsing this repo directly.

## Using this inside Obsidian

The `aigp-certification/` folder is a drop-in EngramQuest Lesson Academy course. Copy the whole folder into your vault at:

```
<vault>/engram-quest/lessons/aigp-certification/
```

No renaming needed — the folder name is already the course slug the plugin expects. `meta.json` ships with all progress flags set to `false`, so it registers as a fresh, unstarted course.

To wire up the review deck, copy the two files from `review/` into your vault's `engram-review/ai-cards/` and `engram-review/hints/` respectively, keeping their filenames.

## Sources

Every external source is cited as an outbound hyperlink with attribution text. No third-party prose is reproduced. Sources include the IAPP certification page, the EU AI Act (via artificialintelligenceact.eu), NIST, ISO, the OECD, the Council of the EU, and one arXiv paper on model cards.

## On how this was made

This course was generated with AI assistance and reviewed by a human against primary sources, including live verification of the regulatory position rather than reliance on model memory. It is a study aid, not legal advice and not an official exam preparation product. If a specific claim matters — for your exam or for a real governance decision — follow the citation and confirm it at the source.

Corrections are welcome.

## License

Not licensed for redistribution. All rights reserved.

The original prose here is the author's, but the course is organized against IAPP's exam blueprint and uses IAPP's trademarks nominatively. Licensing terms are deliberately unresolved pending a decision on that; do not assume permission to redistribute or adapt.
