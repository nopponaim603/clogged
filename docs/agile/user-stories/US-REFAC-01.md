# User Story: US-REFAC-01 - Refactor Preparation and Handoff

**Status:** Planned
**Epic:** [Product Backlog](../01-product-backlog.md)
**Owner:** เอกราช สถานสถิตย์ (EikiSawa)
**Estimate:** L
**Due:** 2026-12-06

## Description

As a developer, I want a verified refactor handoff so that the first code change is small, behavior-preserving, and reversible.

## Acceptance criteria

1. [ ] The plan starts with a deterministic characterization or a documented pre-change verification.
2. [ ] Each refactor unit has an input, expected behavior, changed boundary, and rollback condition.
3. [ ] Gameplay randomness is the first shared coupling considered for extraction.
4. [ ] The plan preserves serialized Unity component names and script GUIDs until scene migration has direct proof.
5. [ ] The first implementation story is small enough to verify in one pass.
6. [ ] Every unchecked item in the archived V2 stories is either reopened as a new story, rejected with a reason, or linked to existing verified behavior.

## Technical tasks

- [ ] Produce a dependency map for the first extraction.
- [ ] Triage the remaining criteria from archived V2 factory, scene, and UI stories.
- [ ] Record current behavior that the refactor must preserve.
- [ ] Define verification and rollback steps.
- [ ] Create the next implementation story from the accepted first unit.

## Related files

- [Modular Architecture](../../software/08-unity-modular-architecture.md)
- [Randomness Knowledge](../../wiki/development/randomness.md)
- [Weekly Cycle](../sprint-backlogs/2026-W49-documentation-reset.md)
