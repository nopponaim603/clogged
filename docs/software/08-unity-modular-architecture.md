# Unity V2 modular architecture and refactor plan

**Version:** 1.0 | **Last Updated:** 2026-12-03
**Status:** Current architecture target for refactoring

## Goal

This document defines module ownership for the current Unity V2 game and the safe order for refactoring it. It documents structure only. It does not authorize a balance change, a scene rewrite, or a new gameplay feature.

The design starts from current behavior in `Unity-Projects/Assets/V2/` and the confirmed rules in [Core Mechanics](../gdd/01-mechanics.md).

## Design decision

Use application services behind the existing Unity scene components.

The arena selected this base because `GatherDispatchController`, `BaseWorkController`, `DayManager`, and `StarvationController` already form useful command boundaries. Keeping `UnitManager`, `RunResources`, and `DayManager` scene-owned during migration avoids duplicate state and protects Inspector serialization.

Two useful additions come from the alternate designs:

- Commands return immutable transition records and named state deltas.
- The requirements matrix maps each module to the GDD and Agile backlog.

The design rejects an immediate central `RunState`, early assembly definitions, a generic command bus, and dependency injection containers. Those additions would create more movement than the refactor removes.

## Data shapes

Define data before services.

### Identity

```csharp
public readonly struct UnitId
{
    public UnitId(string value) { Value = value; }
    public string Value { get; }
}
```

Use the existing unit name during the first migration. Commands use `UnitId`. Live `UnitCharacter` references stay inside adapters until UI callers move.

### Command envelope

```csharp
public enum CommandErrorCode
{
    None,
    InvalidSelection,
    UnitUnavailable,
    InsufficientActionPoints,
    InsufficientReadiness,
    InsufficientResource,
    RunAlreadyEnded,
    InvalidConfiguration
}

public sealed record CommandResult<T>
{
    public bool Succeeded { get; init; }
    public T Value { get; init; }
    public CommandErrorCode ErrorCode { get; init; }
    public string Message { get; init; }
}
```

A failed command does not partially mutate the run.

### Gather command

```csharp
public sealed record DispatchGatherCommand
{
    public GatherZone Zone { get; init; }
    public IReadOnlyList<UnitId> UnitIds { get; init; }
}

public sealed record GatherTransition
{
    public GatherResultTier Tier { get; init; }
    public int RollValue { get; init; }
    public int SuccessValue { get; init; }
    public IReadOnlyList<UnitId> SentUnitIds { get; init; }
    public IReadOnlyList<UnitDelta> UnitChanges { get; init; }
    public IReadOnlyList<ResourceDelta> ResourceChanges { get; init; }
    public IReadOnlyList<CoreItemKind> CoreItemsObtained { get; init; }
    public int RiskReduced { get; init; }
    public bool Jackpot { get; init; }
}
```

### Base work commands

Use separate commands for operations with different required fields.

```csharp
public sealed record CookCommand
{
    public UnitId WorkerId { get; init; }
    public int RequestedRounds { get; init; }
}

public sealed record HealCommand
{
    public UnitId HealerId { get; init; }
    public UnitId PatientId { get; init; }
    public bool UseMedicine { get; init; }
}

public sealed record WorkshopCommand
{
    public UnitId WorkerId { get; init; }
    public WorkshopMode Mode { get; init; }
    public int RequestedRounds { get; init; }
}
```

All three operations return `CommandResult<BaseWorkResult>`.

### Day command

```csharp
public sealed record EndDayCommand
{
    public int ExpectedDay { get; init; }
}

public sealed record EndDayTransition
{
    public DayEndReport Feeding { get; init; }
    public int DayBefore { get; init; }
    public int DayAfter { get; init; }
    public RunOutcome Outcome { get; init; }
    public bool ContinueSaveRequested { get; init; }
}
```

`ExpectedDay` rejects a repeated click from an obsolete UI state.

Transition records use `init` properties. Services construct their list values from new read-only copies and never expose a mutable backing collection.

## Layer map

```mermaid
flowchart TB
    subgraph Presentation["Presentation"]
        UI["UI views and interaction controllers"]
        Audio["AudioDirector"]
        Dice["DiceRollView"]
        Log["RunLogNarrator and result views"]
    end

    subgraph Application["Application services"]
        Gather["GatherTripService"]
        Work["BaseWorkService"]
        Day["DayService"]
        Feed["FeedingService"]
        Life["RunLifecycleService"]
    end

    subgraph Domain["Rules and data"]
        Units["Unit rules"]
        Resolve["Gather rules"]
        DayRules["Day rules"]
        Inventory["Inventory rules"]
        Results["Commands and transitions"]
    end

    subgraph Runtime["Unity runtime adapters"]
        MB["Existing controllers and managers"]
        Scene["SceneFlow and RunBootstrap"]
        Save["SaveSystem"]
        Random["UnityGameRandom"]
    end

    UI -->|commands| Application
    Application --> Domain
    Runtime --> Application
    Random --> Application
    Application -->|results| Presentation
    Application --> Runtime
```

### Domain rules

Domain rules contain calculations and pure state transitions. They do not reference `UnityEngine`, `MonoBehaviour`, scenes, audio, UI, files, or global singletons.

Current candidates:

- `GatherResolver` calculation and tier rules;
- unit AP and state transitions;
- base-work preview and execution arithmetic;
- end-day preview and feeding order;
- inventory and risk arithmetic.

### Application services

Each service owns one player operation.

| Service | Current entry point | Responsibility |
|---|---|---|
| `GatherTripService` | `GatherDispatchController` | Validate, pay AP and readiness, resolve randomness, apply the outcome, and return one transition |
| `BaseWorkService` | `BaseWorkController` | Plan and execute Cook, Heal, and Workshop commands |
| `DayService` | `DayManager` | Preview and apply end-day order, outcomes, refresh, and save request |
| `FeedingService` | `StarvationController` | Validate and apply one manual feed |
| `RunLifecycleService` | `SceneFlow`, `RunBootstrap`, and `SaveSystem` | Coordinate new run, continue, restore, retry, and terminal cleanup |

### Unity runtime adapters

Existing scene components stay as the runtime edge during migration.

- `UnitManager` keeps roster ownership.
- `RunResources` keeps resource ownership.
- `DayManager` keeps the day and terminal outcome until its facade no longer owns write state.
- `SaveSystem` owns file I/O.
- `SceneFlow` owns scene loading.
- `RunBootstrap` owns initialization order.
- `AudioDirector`, `DiceRollView`, and log views consume command results.

Do not keep writable copies in an adapter and a domain aggregate at the same time.

### Presentation

Presentation reads snapshots and calls application commands. It does not calculate balance rules.

`SkillFlowController` owns pending interaction intent, but it must stop reconstructing AP and material costs. `GatherDispatchPanel` must submit one gather command instead of coordinating state from several managers.

## Dependency rules

1. Domain rules depend on plain C# data only.
2. Application services depend on domain rules and explicit state adapters.
3. Unity adapters may use `MonoBehaviour`, Inspector data, scene lookup, and global APIs.
4. Presentation reads queries and issues commands.
5. Presentation and audio do not mutate run state.
6. Save DTOs do not become domain contracts.
7. Logs, audio, statistics, and saves observe completed command results.
8. A controller facade may forward a command. It must not execute the same mutation in parallel with a service.
9. A random call in domain rules uses an explicit gameplay random input.
10. A module adds an interface only when the interface is a real runtime or test boundary.

## Gameplay randomness

Add one required application port.

```csharp
public interface IGameplayRandom
{
    int NextInt(int minInclusive, int maxExclusive);
    bool Chance(float probability);
}
```

`UnityGameplayRandom` wraps `UnityEngine.Random` in the first migration. Tests use a scripted implementation.

Gameplay sources:

- gather D100;
- Hard Success bonus selection;
- trait chance and recipient;
- injury victim;
- trait name;

Presentation sources remain separate:

- dice tumble and temporary digits;
- run music and win audio variation;
- Core Item orange or yellow art variant;
- cosmetic visual effects.

See [Randomness in clogged](../wiki/development/randomness.md) for the source inventory, seed policy, and test matrix.

## Current flow

### Gather

```mermaid
sequenceDiagram
    participant UI as Gather UI
    participant Map as GatherMapController
    participant Service as GatherTripService
    participant Rules as Gather rules
    participant State as Scene state adapters
    participant Out as Dice, log, and result views

    UI->>Map: Select zone and units
    UI->>Map: Confirm
    Map->>Service: DispatchGatherCommand
    Service->>State: Validate and build transition inputs
    Service->>Rules: Resolve roll and outcome
    Rules-->>Service: GatherTransition
    Service->>State: Apply unit, resource, risk, and Core Item changes
    Service-->>Map: CommandResult<GatherTransition>
    Map-->>Out: Existing result event
```

### Base work

`SkillFlowController` creates one of the explicit work commands. `BaseWorkController` forwards the command to `BaseWorkService`. The service asks previews from the domain rules, then applies one completed transition.

### End day

Preserve this order:

1. Check an existing complete Core Item set.
2. Feed eligible units in roster order.
3. Advance the day.
4. Check all units lost, all units incapacitated, and the deadline.
5. Refresh surviving units.
6. Emit the new-day state.
7. Save a continuing run.

The preview and execution paths must use the same day plan.

## Persistence boundary

Keep `SaveData` version 2 as an external DTO during refactoring. `SaveSystem` may read and write the DTO. Application and domain contracts do not depend on JSON, file paths, or Unity filesystem APIs.

`RunBootstrap` applies a valid save as one completed restore operation before exposing state to UI. Save version mismatches remain explicit failures. Add migration support only in a separate persistence story.

## Behavior that the refactor must preserve

- 1 or 2 eligible units may dispatch.
- Every selected unit pays the full AP cost and one readiness point.
- A trip resolves synchronously.
- The current tier evaluation order remains Fumble, Hard Success, Regular, then Failure.
- A failure injures one selected unit.
- A fumble injures all sent units and grants the documented negative traits.
- Base work stops when AP or materials run out and reports completed rounds.
- End Day preserves Ann, Boon, Cia, Dan roster order.
- A continuing run saves after the new day starts.
- A terminal run deletes the continuation save.
- A loaded run resumes its saved music track.
- Dice, audio, logs, warnings, and result UI keep their observable order.

## Known behavior decision

The GDD requires Hard Success at `floor(SV / 2)`. Current `GatherResolver.HardSuccessThreshold` uses `SV / 3`.

The refactor must pin the current implementation in characterization checks. Correcting the threshold is a separate behavior-change story. Do not change the rule incidentally while moving code.

## Refactor sequence

Each phase ends with direct verification before the next phase begins.

### Phase 0: characterize current behavior

Add EditMode checks for:

- gather tier and fumble boundaries;
- current Hard Success threshold;
- AP, readiness, and success value;
- core item and jackpot behavior;
- Cook, Heal, medicine, and buff-potion results;
- starvation and manual feeding;
- end-day order and every terminal outcome;
- save version 2 capture and restore.

Record one scripted Core scene run for gather, base work, end day, continue, win, and loss.

### Phase 1: add command result and random seam

Add `CommandResult<T>`, `IGameplayRandom`, and the Unity random adapter. Route gameplay random call sites through the adapter in small units. Leave dice animation and audio randomness local.

Verify that fixed inputs produce the same D100, tier, loot, trait, injury, and Core Item outcomes as the baseline.

### Phase 2: extract pure rules

Remove `RunResources.Instance` from gather calculation. Move day preview and base-work preview calculations into explicit rule inputs.

Verify that a preview and its execution agree for the same state.

### Phase 3: extract BaseWorkService

Keep `BaseWorkController` as the facade. Forward one command at a time and preserve `OnBaseWorkCompleted`, statistics, and audio order.

This is the first full application-service pilot because base work has no random branch.

### Phase 4: extract GatherTripService

Move gather orchestration after base work proves the facade pattern:

1. Validate and pay.
2. Resolve deterministic outcome.
3. Apply state deltas.
4. Publish results, statistics, and outcome checks.

Verify fixed random sequences, named draw counts, and full logical transitions.

### Phase 5: extract DayService and FeedingService

Use one day plan for preview and execution. Preserve roster order and save timing.

Verify all terminal paths and save deletion behavior.

### Phase 6: extract RunLifecycleService

Move new-run, continue, retry, restore, and scene request order behind the lifecycle service. Keep `RunBootstrap` as the Unity initialization adapter.

Verify fresh game, continue, tutorial, retry, and main menu flows.

### Phase 7: migrate UI commands

Move one flow at a time:

1. skill flow;
2. gather flow;
3. end-day and manual feed;
4. continue and run-result actions.

Delete a legacy facade method in the same change as its final caller.

### Phase 8: enforce and remove

After caller migration, add assembly boundaries only where they prevent known dependency mistakes. Remove unused compatibility methods and duplicate direct mutations.

## First implementation slice

The next implementation story is the gameplay random seam.

Change only `GatherResolver`'s D100 draw boundary:

- add `IGameplayRandom`;
- add `UnityGameplayRandom`;
- add a scripted test implementation;
- inject the source through the smallest existing call path;
- keep tier and outcome logic unchanged.

Acceptance checks:

- the same forced roll still produces the same tier;
- production still samples 1 through 100;
- one gather consumes one gameplay roll;
- dice animation and audio do not advance the injected gameplay source;
- tutorial roll behavior remains a one-use override;
- no scene reference or balance value changes.

Do not include trait, loot, injury, music, or save changes in that first slice.

## Rollback rule

If a phase changes a player-visible outcome, event order, random draw count, save field, or scene reference, stop the phase. Revert the phase and strengthen its characterization test before continuing.

## Requirement traceability

| Module | GDD | Agile output |
|---|---|---|
| Units and readiness | [Core Mechanics §2](../gdd/01-mechanics.md#2-unit-system) | Future unit command story |
| Gathering and D100 | [Core Mechanics §4](../gdd/01-mechanics.md#4-send-to-gather--การออกสำรวจ) | First random seam, then gather service |
| Base work | [Core Mechanics §5](../gdd/01-mechanics.md#5-base-work--งานในฐาน) | Base-work service story |
| Day and starvation | [Core Mechanics §3](../gdd/01-mechanics.md#3-day-system) and [§6](../gdd/01-mechanics.md#6-starvation--ความหิว) | Day and feed service story |
| Core Item and run outcome | [Core Mechanics §7](../gdd/01-mechanics.md#7-core-item--เงื่อนไขชนะ) | Lifecycle service story |
| Persistence and onboarding | [Core Mechanics §11](../gdd/01-mechanics.md#11-onboarding--new-game-prompt--tutorial) | Save-boundary story |
| Documentation baseline | This document | [US-DOC-ARCH-01](../agile/user-stories/US-DOC-ARCH-01.md) |
| Refactor handoff | First implementation slice | [US-REFAC-01](../agile/user-stories/US-REFAC-01.md) |

## Verification levels

| Level | Evidence |
|---|---|
| Rule | EditMode tests over explicit inputs |
| Service | Command before-and-after transition tests |
| Replay | Same commands and random inputs produce the same state and result |
| Unity smoke | Main menu, tutorial, Core, continue, win, loss, and retry paths |
| Structure | No forbidden domain-to-Unity or presentation-to-state mutation path |

## Related documents

- [Unity V2 System Design](04-unity-system-design.md)
- [Unity V2 Class Diagram](05-unity-class-diagram.md)
- [Core Scene Hierarchy](06-unity-core-scene-hierarchy.md)
- [Randomness in clogged](../wiki/development/randomness.md)
- [Current Agile Cycle](../agile/sprint-backlogs/2026-W49-documentation-reset.md)
