# User Story: US-WIKI-RNG-01 - Randomness Knowledge Base

**Status:** Planned
**Epic:** [Product Backlog](../01-product-backlog.md)
**Owner:** เอกราช สถานสถิตย์ (EikiSawa)
**Estimate:** M
**Due:** 2026-12-05

## Description

As a developer, I want one randomness reference so that gameplay rolls, cosmetic randomness, saves, and tests remain distinct.

## Acceptance criteria

1. [ ] The wiki lists every current gameplay randomness source and the code that owns it.
2. [ ] The wiki separates gameplay randomness from visual, audio, and other presentation randomness.
3. [ ] The page defines seed, replay, save, and deterministic-test expectations.
4. [ ] The refactor proposal does not depend on replacing presentation randomness.
5. [ ] The page links to the modular architecture and refactor handoff.

## Technical tasks

- [ ] Audit `GatherResolver`, `GatherDispatchController`, `RunResources`, `TraitLibrary`, `DiceRollView`, and `AudioDirector`.
- [ ] Add a randomness wiki reference.
- [ ] Add the page to the wiki home and project index.

## Related files

- [Core Mechanics](../../gdd/01-mechanics.md)
- [Randomness Knowledge](../../wiki/development/randomness.md)
- [Weekly Cycle](../sprint-backlogs/2026-W49-documentation-reset.md)
