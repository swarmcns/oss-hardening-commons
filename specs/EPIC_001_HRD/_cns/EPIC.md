---
id: EPIC_001_HRD
title: "OSS Hardening Commons"
status: active
scope: "20 disjoint property-test and boundary-guard hardening cards."
supersedes: []
superseded_by: []
corrects: []
tracked_by: ["_cns/STATE.md"]
open_items: ["execution state: see _cns/STATE.md and cards in _cns/work/"]
created: "2026-12-26"
---

# OSS Hardening Commons — Charter

## Goal and north star

20 disjoint property-test and boundary-guard hardening cards.

## Scope and non-goals

- In scope: disjoint Ready cards for Season 0 contributors.
- Not in scope: destructive host operations or unverified secret handling.
- Interface with other epics: none.

## Standing rules

- Every PR must touch only its card's declared owns_paths.
- Never commit secrets, personal paths, or unverified binaries.

## Specs

None yet.

## Where things live

Decisions in `DECISIONS.md`, work in `work/<ID>.md`, stages/gates in `PLAN.md`, live state in `STATE.md`.
