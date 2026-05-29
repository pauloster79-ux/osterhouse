# Selwood Crescent House Works

## Context

Domestic build at 2601 Selwood Crescent — house renovation and extension.
Architect: Studio Saar (Frome, Somerset). Project ref: SS2601.

This repo tracks the project from a homeowner's perspective: budget,
decisions, programme, materials. The architect manages design and the
contractor (TBD) manages the build programme — don't duplicate their
work, focus on what the homeowner needs to control.

## Scope this year (Phase 1, narrowed)

- Kitchen extension (GF, ~5.2 × 2.2m, ~11.6 m² footprint)
- Master bedroom extension (FF, ~5.2 × 3.2m, ~16.4 m² footprint — what sits below it is TBC, structural support strategy depends on it)
- Total: ~28 m² GIA, ~54 m² of new external wall

Explicitly **not** in scope this year (deferred):
- Side extension and other Phase 2 items (snug, greenhouse, guest bedroom, Jeremy's bedroom)
- General external fabric works on existing house (EWI, render, re-roof)
- Internal strip-out beyond what's needed to tie in the extensions
- Whole-house electrical upgrade
- Rainwater goods, soffits, fascias

Implication: each extension's fabric must be self-compliant on Part L
without relying on later surrounding EWI. Junctions to un-insulated
existing fabric are accepted as future thermal bridges.

## Repository layout

- `phase-1/` — scope and programme for this year's works
- `decisions/` — log of design/material decisions, one file per decision
- `budget.md` — running budget
- `risks.md` — open issues register
- `schedule-of-finishes.md` — homeowner-supplied items, PC sums, finishes spec
- `drawings/` — architect/SE drawings (PDFs, dated)
- `quotes/` — contractor and supplier quotes
- `correspondence/` — significant emails/letters

## Key open decisions

See `decisions/`. Highest-impact opens:
1. Frame system: Larsen truss vs timber stud + local EWI (`0001`)
2. Roof ridge form: solid timber (A) vs glulam curved (B) (`0002`)
3. Roof finish: zinc / shingles / corrugated metal (`0003`)
4. Window supplier: Idealcombi / Velux / Internorm / Rationel (`0005`)

## Notes for Claude

- This is a UK domestic build (Somerset). Use UK terms: m², £, Part L,
  Permitted Development, Building Regs, Building Control, RIBA stages.
- Don't auto-commit — homeowner reviews and commits.
- The Studio Saar Sketchbook 05 (01.05.2026) is the design reference,
  saved at `drawings/2026-05-01_studiosaar-sketchbook-05.pdf`.
- When pricing or estimating, distinguish materials-only from labour
  and from all-in figures. Architect's £/m² in the sketchbook is
  "structure only" — does not include kitchens, finishes, or M&E.
- Distinguish **man-days** (total trade time, ~100–150 across all
  trades for this scope) from **calendar duration** (~4–6 months on
  site). Don't conflate them by multiplying calendar months × crew
  size — that overcounts because the crew isn't on site full-time.
