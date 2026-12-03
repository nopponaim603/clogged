# Randomness in clogged

**Version:** 1.0 | **Last Updated:** 2026-12-03

## Purpose

This page describes randomness in Unity V2. It separates gameplay randomness from visual and audio randomness so a replay, test, or refactor does not change unrelated results.

The modular target is documented in [Unity V2 Modular Architecture](../../software/08-unity-modular-architecture.md).

## Randomness categories

### Gameplay randomness

Gameplay randomness can change run state, an outcome, loot, unit traits, injuries, or persistent data.

| Source | Current owner | Random operation | Persistent effect |
|---|---|---|---|
| D100 gather roll | `GatherResolver.Roll` | Integer from 1 through 100 | Selects result tier |
| Hard Success bonus | `GatherDispatchController` | Chooses one item from a zone bonus pool | Changes inventory |
| Trait grant chance | `GatherDispatchController` | Tests a 50% threshold | Adds a trait |
| Trait recipient | `GatherDispatchController` | Chooses one selected unit | Changes roster state |
| Failure injury victim | `GatherDispatchController` | Chooses one selected unit | Changes unit state |
| Trait name | `TraitLibrary.CreateRandom` | Chooses an unowned name, or any name if the pool is exhausted | Adds a trait name |
| Core Item variant | `RunResources.ResetRun` | Chooses orange or yellow | Saved in run data |

The GDD defines the gameplay rules in [Send-to-Gather](../../gdd/01-mechanics.md#4-send-to-gather--การออกสำรวจ). The current Hard Success implementation remains a known behavior mismatch. The GDD says `floor(SV / 2)`, while `GatherResolver.HardSuccessThreshold` currently uses `SV / 3`. Resolve that as an explicit behavior decision before changing code.

### Presentation randomness

Presentation randomness may change what the player sees or hears, but it must not change gameplay state.

| Source | Current owner | Random operation |
|---|---|---|
| Dice animation | `DiceRollView` | Rotation, bounce frequency, and temporary displayed digits |
| Run music | `AudioDirector` | Selects one background track at run start |
| Win sting | `AudioDirector` | Selects one of two win clips |

Run music selection is saved, so continuing a run keeps the selected track. The saved index is presentation data. It belongs in persistence for audio continuity, but it must not share or advance the gameplay random source.

## Current coupling

The gameplay and presentation call sites use `UnityEngine.Random`. They share Unity's global random stream.

That means a visual dice animation or an audio choice can consume random values before the next gameplay roll. A sequence that looks reproducible in a test can change when presentation timing changes.

Do not fix the problem by disabling randomness. Separate the random sources by purpose.

## Target boundary

Define one gameplay port:

```csharp
public interface IGameplayRandom
{
    int NextInt(int minInclusive, int maxExclusive);
    bool Chance(float probability);
}
```

`GatherResolver`, gather outcome selection, trait selection, and Core Item variant selection should use `IGameplayRandom`.

Keep `UnityEngine.Random` for dice animation, audio, and other cosmetic effects until a separate presentation random source is needed.

## Seed model

A seed must initialize the gameplay random source once per run.

The following values must use the same seeded stream in a defined order:

1. D100 gather roll.
2. Hard Success bonus selection.
3. Trait grant checks and recipient selection.
4. Injury victim selection.
5. Trait-name selection.
6. Core Item variant selection when a new run starts.

Save the seed and the random stream state if exact continuation is a requirement. Saving only the seed restarts the sequence from the beginning and does not reproduce a resumed run.

Store no presentation random state in the gameplay stream.

## Replay states

Three replay levels are useful.

| Level | Requirement |
|---|---|
| Rule replay | Reproduce a tier from an explicit roll and success value |
| Outcome replay | Reproduce loot, trait, and injury choices from a captured gameplay random state |
| Run replay | Reproduce the complete run from player commands, seed, game version, and initial data |

The first refactor needs rule replay. Outcome replay follows the gameplay random source extraction. Full run replay is future scope.

## Test strategy

Use deterministic inputs before changing behavior.

### Rule tests

- SV 0, 49, 50, 99, 100, and values above 100.
- Roll 1, roll at each tier boundary, roll 95, 96, 99, and 100.
- Fumble boundary at SV 49 and SV 50.
- The current Hard Success threshold before deciding whether to change `SV / 3`.

### Outcome tests

- No Hard Success bonus when the tier is not Hard Success.
- One bonus selection per Hard Success.
- Trait selection never produces an out-of-range recipient.
- Failure chooses one eligible injured unit.
- Fumble applies its documented unit effects.

### Independence tests

- Dice animation cannot change the next gameplay roll.
- Audio selection cannot change the next gameplay roll.
- Two game instances with the same seed and commands produce the same gameplay state.

## Current override

`GatherResolver.ForcedRoll` supports a one-use tutorial roll. It is a useful test hook, but it bypasses the random source.

Keep the override at the input boundary. A gameplay test should inject a roll or deterministic source instead of mutating global state. Production code must consume and clear the tutorial override exactly once.

## Refactor order

1. Add characterization checks for the current D100 and tier behavior.
2. Add `IGameplayRandom` without changing call order.
3. Inject the gameplay random source into `GatherResolver` and gather outcome selection.
4. Move trait and Core Item variant selection behind the same run-owned source.
5. Add seed and random-state fields to save data only after continuation tests exist.
6. Replace the one-shot global tutorial override with an explicit injected roll source.
7. Keep presentation randomness independent.

## References

- [Unity V2 System Design](../../software/04-unity-system-design.md)
- [Unity V2 Modular Architecture](../../software/08-unity-modular-architecture.md)
- [Refactor Preparation Story](../../agile/user-stories/US-REFAC-01.md)
- [System Test Guideline](../guidelines/system-test-guideline.md)
