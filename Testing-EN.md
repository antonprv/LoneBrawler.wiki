[🇬🇧 English](Testing-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Testing-RU)

# Testing

## Table of Contents
- [Overview](#overview)
- [Test Infrastructure — ZenjexTestBootstrap](#test-infrastructure--zenjextestbootstrap)
- [Edit Mode Tests](#edit-mode-tests)
- [Play Mode Tests](#play-mode-tests)
- [Performance Tests](#performance-tests)
- [Testing Conventions](#testing-conventions)

---

## Overview

The project has **53 test files** split across two assemblies — `Code.Tests.EditMode` and `Code.Tests.PlayMode`. The test suite covers data integrity, service logic, MonoBehaviour integration, and performance benchmarks.

| Assembly | Framework | Coverage focus |
|---|---|---|
| EditMode | NUnit + NSubstitute | Pure C# logic, data models, services |
| PlayMode | NUnit + NSubstitute + Unity Test Framework | MonoBehaviour lifecycle, physics, integration chains |
| Performance | Unity Performance Testing Package | Hot-path method timings, frame stability |

---

## Test Infrastructure — ZenjexTestBootstrap

All PlayMode tests that involve `ZenjexBehaviour` components require a minimal DI container to be present before `Awake()` fires. `ZenjexTestBootstrap` is a static helper that handles this cleanly.

### Initialising the container

```csharp
[UnitySetUp]
public IEnumerator SetUp()
{
    yield return ZenjexTestBootstrap.Initialize();
    // DI container is now live — safe to add ZenjexBehaviour components
}
```

`Initialize()` creates a `GameObject` with a `TestRootInstaller` component and yields one frame. Unity calls `Awake()` on `TestRootInstaller`, which builds the container and populates `ProjectRootInstaller.RootContainer`. Because `TestRootInstaller` runs at `ExecutionOrder -280`, the container is ready before any `ZenjexBehaviour.Awake()` in the test scene.

### What the test container registers

```csharp
builder.RegisterValue(Substitute.For<ITimeService>(), ...);
builder.RegisterValue(Substitute.For<IInputService>(), ...);
builder.RegisterValue(Substitute.For<IPlayerDataSubervice>(), ...);
builder.RegisterValue(Substitute.For<IGameConfigSubservice>(), ...);
builder.RegisterValue(Substitute.For<IGameLog>(), ...);
builder.RegisterValue(Substitute.For<IAssetLoader>(), ...);
```

All registered dependencies are NSubstitute mocks. If a component has a `[Zenjex]` field not registered here, `ZenjexInjector` logs an error but does not throw — tests are not silently broken.

### Tearing down

```csharp
[TearDown]
public void TearDown()
{
    Object.Destroy(_testGameObject);
    ZenjexTestBootstrap.Cleanup();
}
```

`Cleanup()` uses reflection to null out the static `ProjectRootInstaller.RootContainer` (it has a private setter), then destroys the installer `GameObject`. This is mandatory — the static field would otherwise leak into the next test class, causing false passes or unexpected failures.

### CreatePlayerGameObject helper

`PlayerHealth` and `PlayerDeath` both carry `[RequireComponent]` attributes that auto-add `PlayerAnimator` and `PlayerMove`. Without the helper, Unity adds those components during `AddComponent<PlayerDeath>()`, and they start ticking immediately — before `ZenjexInjector` has filled `ITimeService` and `IInputService`, causing cascading `NullReferenceException`s.

`CreatePlayerGameObject()` pre-adds `CharacterController`, a stub `Animator`, `PlayerAnimator`, and `PlayerMove` in the correct order, then **disables** the last two so their `Update()` loops do not run during tests. The test then adds the component under test on top of this stable foundation.

---

## Edit Mode Tests

### SaveData

Tests verify the full `GameProgress` object graph — every domain section is tested independently and then composed.

**`GameProgressTests`** — validates that a freshly constructed `GameProgress` passes `IsValid()`, that all domain sections are non-null, and that an empty/default-constructed progress fails validation.

**`PLayerStateTests`** and **`PlayerStatsTests`** — verify that stat values match the mock `IPlayerDataSubervice` data and that `IsValid()` fails when any critical value is zero.

**`BuffsRegistryTests`** and **`BuffSaveEntryTests`** — verify serialisation of buff snapshots, including `RemainingDuration` and `BuffState`, plus edge-case files covering null registries and zero-count lists.

**`EnemiesKilledTests`** — verifies that `HashSetData<string>` initialises correctly and that spawner IDs can be added and queried.

**`SoulsCollectedTests`** — verifies amount tracking and that `LeftSpawners` `DictionaryData` starts empty.

**`WorldDataTests`** and **`TransformOnLevelTests`** — verify position/rotation data integrity and the `IsValid()` guard logic for `_initialSave`.

### Inventory

**`InventorySaveDataTests`** — verifies slot count after `InitializeSlots`, that all slots default to empty, and that calling `InitializeSlots` a second time overwrites the first call cleanly.

**`InventorySlotDataTests`** — verifies constructor defaults, `IsEmpty` logic, `Set()` and `Clear()` behaviour.

**`InventoryServiceTests`** — integration tests for the `InventoryService`: adding items, removing items, slot selection, and edge cases (adding to a full inventory, stacking identical items).

### Custom Collections

**`DictionaryDataTests`** — serialisation round-trip (add entries → `OnBeforeSerialize` → `OnAfterDeserialize` → verify dictionary), null-key handling, duplicate-key rejection, `ForceSerialization()` behaviour.

**`HashSetDataTests`** — same pattern applied to `HashSetData<T>`.

**`PairDataTests`** — verifies the `PairData<TKey, TValue>` struct equality and serialisation.

### Custom Types

**`Vector3DataTests`**, **`QuatDataTests`**, **`TransformDataTests`** — verify JSON round-trip, conversion to/from Unity types, and edge cases (zero vectors, identity quaternion).

**`TransformOnLevelTests`**, **`WorldDataTests`** — `IsValid()` guard tests for save data types.

### FastMath

**`FMathTests`** — covers `FastSqrt`, `FastInvSqrt` (including the precise double-iteration mode), `Clamp`, `FastNormalize`, `FastLength`, `FastDistance`, and `DistanceSquared`. All float comparisons use a tolerance of `0.01f`. One test specifically verifies that the precise mode (`prescise: true`) is more accurate than the default single-iteration result.

**`FastMathExtensionsTests`** — covers the extension methods on `Vector3` and `float3`.

### DevConsole

**`ConsoleStateTests`** — verifies message list management, filter application, and `Clear()` behaviour.

**`CommandHistoryTests`** — verifies up/down navigation through history entries, wrap-around at boundaries, and empty-history guard.

**`DevConsoleServiceTests`** — integration test verifying that `Execute()` dispatches to the correct `IConsoleCommand` and that unknown commands produce an error message.

Per-command tests (`ClearCommandTests`, `FilterLogsCommandTests`, `HelpCommandTests`, `LogStatsCommandTests`, `SetFPSCommandTests`, `ToggleUnityLogsCommandTests`) verify argument validation, output message content, and side effects on mock dependencies.

### Services

**`BuffTrackerServiceTests`** — verifies `AddBuff`, `RemoveBuff`, `GetPlayerBuffs`, `WriteToProgress` (snap-shot correctness, Disabled buffs are excluded), `ReadProgress` (restore routing per `ActivationType`), and `Cleanup`.

**`DragDropServiceTests`** — verifies drag source/target registration, transfer logic, and invalid transfer rejection.

**`LootTrackerServiceTests`** — verifies reactive loot count updates and `WriteToProgress` / `ReadProgress` round-trip.

**`PersistentProgressServiceTests`** — verifies that `Progress` and `SystemSettings` are stored and retrieved correctly, and that the `ProgressKey` and `SystemSettingsKey` are distinct.

### Extensions

**`ArrayExtensionsTests`** and **`FunctionalExtensionsTests`** — verify `With<T>` chaining, conditional `With`, and `Empty<T>` on reference arrays.

---

## Play Mode Tests

### Smoke

**`MonoBehaviourSmokeTests`** — verifies that every critical `MonoBehaviour` component can be added to a `GameObject` without throwing: `PlayerHealth`, `PlayerDeath`, `EnemyHealth`, `EnemyDeath`, `SaveComponent`, `TriggerObserver`, `UniqueId`, `AsyncStartMonoBehaviour`. A composite test adds all of them to a single `GameObject` in one `Assert.DoesNotThrow` block.

The `AsyncStartMonoBehaviour` test specifically asserts that `IsInitialized` is `false` by default — it must not self-initialise.

### Integration — Enemies

**`AggroTests`** — builds a real `Aggro` component with a `TriggerObserver` collider zone and a mock `IMovableAgent`. Tests: agent starts stopped after `ManualStart()`; player entering trigger calls `ContinueFollowing()`; player exiting trigger does NOT call `StopFollowingImmediately()` immediately (respects `followDelay`); after waiting longer than `followDelay`, `StopFollowingImmediately()` is called; `Deactivate()` / `Activate()` toggle `enabled`; destroying the object does not throw.

**`EnemyHealthTests`** — verifies `TakeDamage` reduces `CurrentHealth`, clamping at zero; `Heal` increases it, clamping at `MaxHealth`; the `IsDead` observable fires when health reaches zero.

**`EnemyDeathIntegrationTests`** — constructs both `EnemyHealth` and `EnemyDeath` on the same `GameObject`. Verifies the full lifecycle: full health on start, death animation triggered when health reaches zero, `DisappearDelay` observed before `GameObject` is destroyed.

### Integration — Player

**`PlayerHealthTests`** — mirrors `EnemyHealthTests` for the player side, including save/restore via `ReadProgress` / `WriteToProgress`.

**`PlayerDeathTests`** — verifies the death chain: health reaches zero → death animation triggered → `GameStateMachine.EnterState<MainMenuState>()` called after death delay.

### Infrastructure

**`SaveComponentTests`** — verifies that `SaveComponent` calls `ISaveLoadService.SaveProgress()` when its `Save()` method is triggered.

**`TriggerObserverTests`** — verifies that `OnTriggerEntered` and `OnTriggerExited` observables fire correctly when a collider enters/exits.

**`AsyncStartMonoBehaviourTests`** — verifies that `IsInitialized` transitions to `true` after `StartAsync()` completes.

---

## Performance Tests

Performance tests use the **Unity Performance Testing Package** (`Measure.Method` and `Measure.Frames`).

### `PlayerHealth_TakeDamage_PerformanceUnder1ms`

```
Warmup count:      5 runs
Measurement count: 20 measurements
Iterations per measurement: 1 (each iteration calls TakeDamage 100×)
```

Baseline: player health set to 1 000 000; each call subtracts 0.001, so the player never dies during measurement, isolating the pure method cost from any death-chain callbacks.

### `EnemyHealth_TakeDamage_PerformanceUnder1ms`

Same structure as the player test, applied to `EnemyHealth` with `MaxHealth = 1 000 000`.

### `GameObject_CreateAndDestroy_WithComponents_Under5ms`

```
Warmup count:      3
Measurement count: 10
```

Creates a player `GameObject` with all required components (via `CreatePlayerGameObject()`) then calls `DestroyImmediate`. Measures the overhead of the full component registration and injection pipeline on instantiation.

### `FrameTime_WithActivePlayerHealth_IsStable`

```
Warmup count:      5 frames
Measurement count: 20 frames
```

Uses `Measure.Frames()` to sample per-frame time with a live `PlayerHealth` component ticking. The assertion is that frame-time variance stays within Unity Performance Testing Package's default tolerance bands.

---

## Testing Conventions

- **Arrange–Act–Assert** — all test methods follow this pattern without comments; the structure is clear from spacing.
- **Fixture isolation** — every test class creates fresh objects in `[SetUp]` / `[UnitySetUp]` and destroys them in `[TearDown]` / `[UnityTearDown]`. No shared state between tests.
- **Mock strategy** — NSubstitute is used for all interface mocks. Concrete dependencies that are cheap to construct (ScriptableObjects, plain C# data classes) are instantiated directly rather than mocked.
- **Tolerance** — float comparisons use `Is.EqualTo(x).Within(tolerance)`. FastMath tests use `0.01f`; performance tests rely on the Package's built-in sample aggregation.
- **`ZenjexTestBootstrap` contract** — every PlayMode test that touches `ZenjexBehaviour` must call `Initialize()` in set-up and `Cleanup()` in tear-down. Failing to call `Cleanup()` causes static state leakage.

<!-- 📸 Screenshot: Unity Test Runner with all tests passing, green -->
