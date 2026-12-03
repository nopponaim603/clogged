# User Story: US-DOC-ARCH-01 - Current Modular Architecture Baseline

**Status:** Planned
**Epic:** [Product Backlog](../01-product-backlog.md)
**Owner:** เอกราช สถานสถิตย์ (EikiSawa)
**Estimate:** L
**Due:** 2026-12-04

## Description

As a developer, I want current modular boundaries and dependencies so that I can change one system without guessing across the project.

## Acceptance criteria

1. [ ] The architecture document maps the current V2 code, scene composition, data flow, and event flow.
2. [ ] Every module has one owner, a public contract, and explicit dependencies.
3. [ ] The document separates domain rules, application orchestration, presentation, persistence, and runtime composition.
4. [ ] The refactor order names behavior checks for each unit.
5. [ ] No stale claim remains about one scene, random cave placement, probabilistic Core Item drops, missing save data, or a missing run-end screen.

## Technical tasks

- [ ] Reconcile `docs/software/04-unity-system-design.md` with the current `Unity-Projects/Assets/V2/` implementation.
- [ ] Add a modular architecture and refactor plan.
- [ ] Link the current architecture from the project index, wiki, backlog, and changelog.

## Related files

- [Unity V2 System Design](../../software/04-unity-system-design.md)
- [Core Mechanics](../../gdd/01-mechanics.md)
- [Weekly Cycle](../sprint-backlogs/2026-W49-documentation-reset.md)
