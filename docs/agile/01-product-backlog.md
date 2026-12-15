# clogged — Product Backlog

**Version:** 2.0 | **Last Updated:** 2026-12-03
**Current cycle:** [2026-W49 documentation reset](./sprint-backlogs/2026-W49-documentation-reset.md)

## Active queue

The active queue contains only work approved for the current planning cycle. Older completed work and unfinished legacy scope live under [User Story Archives](./user-stories/archives/).

| ID | User story | Owner | Estimate | Due | Status |
|---|---|---|---:|---:|---|
| [US-DOC-ARCH-01](./user-stories/US-DOC-ARCH-01.md) | As a developer, I want current modular boundaries and dependencies so that I can change one system without guessing across the project | เอกราช | L | 2026-12-04 | Planned |
| [US-WIKI-RNG-01](./user-stories/US-WIKI-RNG-01.md) | As a developer, I want one randomness reference so that gameplay rolls, cosmetic randomness, saves, and tests remain distinct | เอกราช | M | 2026-12-05 | Planned |
| [US-REFAC-01](./user-stories/US-REFAC-01.md) | As a developer, I want a verified refactor handoff so that the first code change is small, behavior-preserving, and reversible | เอกราช | L | 2026-12-06 | Planned |

## Definition of ready

An item enters the active queue only when it has:

- one named owner;
- a traceable source in the GDD, current code, or a verified audit;
- acceptance criteria that an engineer can check on disk or in Unity;
- no hidden dependency on an archived story.

## Archive policy

- Move a story with verified acceptance criteria to archives as `Done`.
- Move incomplete or superseded scope to archives without changing it to `Done`.
- Reopen archived work as a new story only after a code or design review confirms the current requirement.
- Do not reuse a story ID for a different requirement.

## Archived work

### Completed

These prototype stories are historically complete. Their checked criteria and cited implementation are the available evidence; the current reset did not rerun the archived Phaser runtime.

- [US-CREW-01](./user-stories/archives/US-CREW-01.md)
- [US-MISSION-01](./user-stories/archives/US-MISSION-01.md)
- [US-TIME-01](./user-stories/archives/US-TIME-01.md)
- [US-MISSION-02](./user-stories/archives/US-MISSION-02.md)
- [US-TIME-02](./user-stories/archives/US-TIME-02.md)
- [US-BASE-02](./user-stories/archives/US-BASE-02.md)

### Incomplete or superseded

- [US-FOOD-02](./user-stories/archives/US-FOOD-02.md), legacy Phaser starvation design
- [US-MAP-01](./user-stories/archives/US-MAP-01.md), legacy procedural map design
- [US-EQUIP-01](./user-stories/archives/US-EQUIP-01.md), legacy crew equipment design
- [US-V2-FACTORY-01](./user-stories/archives/US-V2-FACTORY-01.md), partially implemented V2 work pending verification
- [US-V2-SCENE-01](./user-stories/archives/US-V2-SCENE-01.md), partially implemented V2 work pending verification
- [US-V2-UI-01](./user-stories/archives/US-V2-UI-01.md), partially implemented V2 work pending verification
- [V2 Task Overview](./user-stories/archives/V2-TASK-OVERVIEW.md), historical ownership and interface allocation

No functional V2 criteria were reopened as part of the documentation reset. [US-REFAC-01](./user-stories/US-REFAC-01.md) must triage the remaining criteria and create new current stories before implementation resumes.

## Source documents

- [Core Mechanics](../gdd/01-mechanics.md)
- [Unity V2 System Design](../software/04-unity-system-design.md)
- [Sprint Planning](./02-sprint-planning.md)
- [Team](./team.md)
