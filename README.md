# Everywhere Atlas

Editable reference architectures for *Governing AI Everywhere* by
Kanan Suba — the companion plate set to the book.

**16 plates**, numbered 1–16 throughout the book and this set. Every
plate carries the same notation legend, a numbered control overlay,
and one anti-pattern, and is grayscale-safe: meaning is carried by
shape, line style, hatching, and text labels, never color alone.

Repository and releases:
**https://github.com/kanansuba/governing-ai-everywhere-atlas**

## What's included

| Format | Where | What it is |
|---|---|---|
| draw.io templates (×16) | `templates/drawio/plate-NN-*.drawio` | The editable source for each plate — boxes, arrows, labels, control overlay |
| PNG images (×16) | `plates/plate-NN-*.png` | Each plate at 1650 × 2250 px (5.5 × 7.5 in at 300 dpi), ready to drop into documents and wikis |
| Plates PDF | `templates/pdf/governing-ai-everywhere-atlas-plates.pdf` | All 16 plates in one PDF, one plate per page (6 × 9 in pages), with bookmarks |
| A3 posters PDF | `posters/governing-ai-everywhere-atlas-a3-posters.pdf` | All 16 plates as A3 posters in one combined PDF, one poster per A3 page, with bookmarks |
| PowerPoint | `templates/pptx/governing-ai-everywhere-atlas-plates.pptx` | 16 slides (16:9), one plate per slide with its title — a starting deck for reviews and board sessions |

Plus this README, `LICENSE.md`, and `CHANGELOG.md`. That is the whole
set — no account, sign-up, or email address is needed to use any of it.

## The 16 plates

| # | Plate | Book chapter |
|---|---|---|
| 1 | Whole-Estate AI Governance Grid (7 Surfaces × 5 Control Planes) | Chapter 1 |
| 2 | Employee Browser / SaaS AI + Intake Lanes | Chapter 6 |
| 3 | Developer API Gateway + Secure SDLC | Chapter 7 |
| 4 | Laptop Agent Sandbox | Chapter 8 |
| 5 | MCP: Public vs Vendor vs Internal Servers | Chapters 8 + 19 |
| 6 | Plugins / Extensions Permission Flow | Chapters 8 + 20 |
| 7 | SaaS-Embedded / Low-Code Agent | Chapter 9 |
| 8 | Data-Platform Agent Data-Plane | Chapter 9 |
| 9 | Internal RAG + Customer Chatbot | Chapter 10 |
| 10 | Model Lifecycle + Registry Promotion | Chapters 13 + 17 |
| 11 | Multi-Cloud Parity: One Policy, Every Cloud | Chapter 22 |
| 12 | Safe Playground / Sandbox Graduation | Chapter 11 |
| 13 | Agent Identity + Delegation Chain | Chapter 18 |
| 14 | Incident-Response Kill-Switch Architecture | Chapter 28 |
| 15 | FinOps Metering + Budget Guardrails | Chapter 31 |
| 16 | AI Registry + Catalog Lifecycle | Chapter 33 |

Chapter 32 re-uses Plates 2, 5, 7, 8, 9, 13, and 14 as
canonical-pattern one-pagers; they are the same plates, not extra
files.

## How to use each format

**draw.io (editable templates).** Open any `.drawio` file in
[diagrams.net](https://app.diagrams.net) in a browser or in the free
draw.io desktop app — no account needed. Every box, arrow, and label
is a real editable shape: rename systems to match your estate, delete
surfaces you do not have, add your own controls, then export to PNG,
PDF, or SVG for your internal standard. Two rendering notes: lane
hatching does not survive into draw.io fills, so lane boxes carry
their GREEN / YELLOW / RED label in text; agent boxes are tagged
"[agent: double border]".

**PNG.** Drop a plate straight into a document, wiki page, or ticket.
At 300 dpi it prints crisply at 5.5 × 7.5 in and stays legible scaled
to a full A4/Letter page.

**Plates PDF.** One file for reading, sharing internally, or printing
the whole set. Use the bookmarks to jump to a plate; print at 100%
(actual size) for the intended 6 × 9 in page, or "fit" to A4/Letter.

**A3 posters.** One combined PDF with one poster per A3 page — to
print a single poster, print just that page (page number = plate
number) at 100% / actual size on A3. The plates are grayscale, so a
mono printer or photocopier loses nothing. Effective resolution at
A3 is about 150 dpi, and the smallest plate text scales up to roughly
16 pt, so posters stay readable across a workshop table.

**PowerPoint.** Open the `.pptx` and present, or copy the slides you
need into your own deck. Each slide carries the plate, its title, the
book chapter, and the name of its editable draw.io template; speaker
notes repeat that pointer. The plates are images on the slides — to
change the diagram itself, edit the draw.io template and re-export.

## Notation (same on every plate)

| Symbol / label | Meaning |
|---|---|
| ○ + name | Human actor and role (employee, developer, approver, customer) |
| Double-border box | AI agent/assistant acting with tools |
| Rounded box | Model or model endpoint; label states deployment (API / local / embedded) |
| Cylinder (ellipse top) | Data store / index / log store |
| Thick-border gray box | Registry / catalog — the system of record |
| Box + class tag R/W/D/X/F | Tool/MCP server/plugin: Read, Write, Destructive, eXternal-send, Financial |
| Solid arrow | Data flow; label states data-tier ceiling where relevant |
| Dashed arrow | Control/policy flow (registry, lane decision, allowlist) |
| Dotted arrow | Telemetry/logging flow to SIEM |
| Black disc with white number | Control point; the number keys to the plate's control overlay list (a box may carry two discs when it holds two controls) |
| `ID:` in a box label | Identity/delegation point; label states identity type |
| `H:` in a box label / gate diamond | Human-approval point (gate diamonds are lane/approval decisions) |
| Black octagon | Kill switch / containment point |
| Dashed enclosure with owner label | Trust boundary; label states owner (enterprise, vendor, sandbox) |
| Dashed outline on a single box | Control/check box (intake, gateway, permission check) |
| GREEN ● plain / YELLOW ◐ `///` hatch / RED ■ `xxx` cross-hatch | Lane for the depicted combination — shape, symbol, and hatching, never color alone |

## License

Internal reuse and adaptation by book buyers and readers is
permitted; redistribution or resale of the set is not. The full
terms, including attribution to Kanan Suba and the as-is / no-warranty
notice, are in `LICENSE.md`.

## Versions

Releases are versioned and listed in `CHANGELOG.md`; download the
latest release zip from
https://github.com/kanansuba/governing-ai-everywhere-atlas/releases
This README describes release **v1.2**.

— Kanan Suba
