# Changelog — Everywhere Atlas

Companion plate set for *Governing AI Everywhere* by Kanan Suba.
Repository: https://github.com/kanansuba/governing-ai-everywhere-atlas

## v1.2 — 2026-12-20

Plate artwork corrected so badges, legend, and control lists match;
all formats rebuilt from the corrected plates. No plate added,
removed, or renumbered — still **16 plates**.

Fixed:

- **Badges match control lists on every plate.** Plates 1, 2, 5, 7,
  and 8 listed six controls but never showed badge 6; Plate 1 showed
  only badge 1. Plate 1 now carries badges 2–6 on the grid (across a
  row, down a column, an ungoverned cell, a bracket over the MCP rows
  S2–S5, grid corner for scoring). On Plate 8 egress is now badge 5
  (audit/kill badge 6); on Plate 10 retirement is badge 6
  (rollback/kill badge 3). A box holding two controls carries two
  black number discs.
- **Plate 14 follows Chapter 28's order:** freeze triggers and
  suspend agent identity, quarantine queues, then cut egress and
  tools, preserve/scope/decide, registry runbook and tested kill
  switch. Step numbers removed from box labels so they cannot clash
  with badge numbers.
- **Legend describes the art as drawn:** black disc with white
  number = control point, `ID:`/`H:` label prefixes, gate diamonds,
  black octagon = kill switch, lane hatching GREEN ● plain /
  YELLOW ◐ `///` / RED ■ `xxx`. The full notation table is now in
  this README as well as on every plate.
- **U.S. spelling** throughout the plates and this set (catalog,
  center, license).
- **Lines clear of text** on Plates 2, 6, 8, 9, and 13: edge labels
  moved, shortened, or dropped; discovery, dual-check, and step-up
  arrows rerouted clear of boxes and badges.
- draw.io templates regenerated to match the corrected plates,
  including `[control N]` tags for every badge; plates PDF, A3
  posters PDF, and PowerPoint rebuilt from the corrected PNGs
  (`atlas/build_atlas.py` in the source tree).

## v1.1 — 2026-12-20

The full format set, built from the same 16 fixed plates as v1.0.
No plate artwork changed in this release.

Added:

- **Plates PDF** (`templates/pdf/governing-ai-everywhere-atlas-plates.pdf`)
  — all 16 plates in one PDF, one plate per 6 × 9 in page, bookmarked
  by plate.
- **A3 posters PDF** (`posters/governing-ai-everywhere-atlas-a3-posters.pdf`)
  — one combined PDF with one poster per A3 page (16 pages,
  bookmarked; print a single page for a single poster).
- **PowerPoint deck** (`templates/pptx/governing-ai-everywhere-atlas-plates.pptx`)
  — 16 slides (16:9), one plate per slide with title, chapter tag,
  and speaker notes pointing at the editable draw.io template.

Changed:

- `LICENSE.md` finalized: internal-reuse and adaptation grant for
  book buyers/readers, no redistribution or resale of the set,
  attribution to Kanan Suba, as-is with no warranty.
- `README.md` rewritten to describe the formats actually included,
  with usage instructions for draw.io, PNG, PDF, A3, and PowerPoint,
  and the GitHub repository address.
- Release packaging: `governing-ai-everywhere-atlas-v1.1.zip`
  contains the draw.io templates, PNGs, plates PDF, A3 posters PDF,
  PowerPoint deck, README, LICENSE, and this CHANGELOG.

## v1.0 — 2026-12-20

Initial plate set.

- **16 plates** (Plates 1–16), each as a PNG image
  (`plates/plate-NN-*.png`, 1650 × 2250 px, 300 dpi, grayscale-safe)
  and an editable draw.io template
  (`templates/drawio/plate-NN-*.drawio`).
- Plate 1 is the Whole-Estate AI Governance Grid
  (7 Surfaces × 5 Control Planes).
- Shared notation legend, numbered control overlay, and one
  anti-pattern on every plate; chapter tags match the book's
  renumbered chapters.
- README, license, and changelog included in first form
  (superseded by the finalized versions in v1.1).
