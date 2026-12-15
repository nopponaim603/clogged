# 2026-W49 documentation reset

**Goal:** Close stale Agile scope and prepare a current, modular Unity V2 refactor plan
**Timeline:** 2026-12-03 to 2026-12-06
**Owner:** เอกราช สถานสถิตย์ (EikiSawa)
**Status:** Planned

## Scope

This cycle updates documents only. It does not move runtime code, rename Unity components, or change game behavior.

| Day | Story | Output | Verification |
|---:|---|---|---|
| 2026-12-03 to 2026-12-04 | [US-DOC-ARCH-01](../user-stories/US-DOC-ARCH-01.md) | Current architecture modules, boundaries, dependencies, and migration order | Every named script and scene path exists. Every module maps to current code. |
| 2026-12-04 to 2026-12-05 | [US-WIKI-RNG-01](../user-stories/US-WIKI-RNG-01.md) | Randomness reference for gameplay, presentation, seed, save, and testing | Every gameplay random call has an owner and test strategy. |
| 2026-12-05 to 2026-12-06 | [US-REFAC-01](../user-stories/US-REFAC-01.md) | First refactor slice, behavior contract, dependencies, rollback, and verification | The first slice changes one boundary and can finish in one focused implementation story. |

## Work sequence

1. Audit current state before editing any architecture claim.
2. Separate gameplay randomness from presentation randomness.
3. Define typed command and result data before naming services.
4. Choose one first refactor unit.
5. Record behavior checks and rollback before code implementation.
6. Update all hubs and verify internal Markdown links.

## Definition of done

- [ ] Old completed stories are archived as done.
- [ ] Old incomplete stories are archived without changing them to done.
- [ ] Active backlog contains only the three work items in this cycle.
- [ ] Architecture documentation matches current V2 code.
- [ ] Randomness knowledge covers every gameplay random call.
- [ ] Refactor handoff identifies one first unit, behavior checks, dependencies, and rollback.
- [ ] Project index, wiki, backlog, Kanban, and changelog agree on the current cycle.

## Risks

| Risk | Control |
|---|---|
| A historical story appears complete because code changed later | Require direct implementation evidence and preserve open criteria |
| A refactor plan starts from folder names instead of behavior | Define typed commands, state ownership, and observable results first |
| Unity scene links break after script movement | Keep serialized class names and GUIDs stable until scene verification |
| Global Unity randomness makes tests nondeterministic | Isolate gameplay randomness first and leave cosmetic randomness outside the domain |

## Related documents

- [Product Backlog](../01-product-backlog.md)
- [Sprint Planning](../02-sprint-planning.md)
- [Kanban Board](../kanban.md)
- [Modular Architecture](../../software/08-unity-modular-architecture.md)
- [Randomness Knowledge](../../wiki/development/randomness.md)
