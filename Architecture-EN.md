[🇬🇧 English](Architecture-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Architecture-RU)

# Architecture

## Table of Contents
- [Overview](#overview)
- [Game State Machine](#game-state-machine)
- [Dependency Injection — Zenjex](#dependency-injection--zenjex)
- [Addressables & Asset Management](#addressables--asset-management)
- [InstallerFactory & Bootstrap Sequence](#installerfactory--bootstrap-sequence)

---

## Overview

The project is structured around three foundational pillars: a **Game State Machine** that drives the application lifecycle, a **custom DI framework (Zenjex)** that wires all services together, and **Unity Addressables** wrapped with a caching layer for on-demand asset loading. Together they define the startup sequence, the ownership of all runtime objects, and the contract between systems.

---

## Game State Machine

### Purpose

The `GameStateMachine` is the single entry point for all major application state transitions. It owns exactly one active state at a time and is the only place where scene loads, game restarts, and menu transitions are initiated.

### State types

Two interfaces define the contract for all states:

```csharp
public interface IGameState : IGameExitableState
{
    void Enter();
}

public interface IGamePayloadedState<TPayload> : IGameExitableState
{
    void Enter(TPayload payload);
}
```

`IGameExitableState` adds `Exit()` and `StateType Type { get; }`, so the machine can always exit the current state before entering the next one — regardless of which concrete class is active.

### Transition flow

```
BootstrapperState
    │  loads Addressables, builds DI container, initialises services
    ▼
LoadProgressState
    │  reads PlayerPrefs / cloud save, validates GameProgress
    ▼
MainMenuState
    │  creates main menu UI, waits for player input
    ▼
LoadLevelState  ← receives string payload (level key)
    │  saves current progress, loads scene additively, spawns player
    ▼
GameLoopState
    │  starts LiveProgressSync, activates gameplay
```

### Machine implementation

The machine itself holds no game logic. It only calls `Exit()` on the outgoing state, resolves the new one through `StateFactory`, and calls `Enter()` / `Enter(payload)`:

```csharp
public void EnterState<TState>() where TState : class, IGameState
{
    IGameState gameState = ChangeState<TState>();
    gameState.Enter();
}

public void EnterState<TState, TPayload>(TPayload payload)
    where TState : class, IGamePayloadedState<TPayload>
{
    IGamePayloadedState<TPayload> gameState = ChangeState<TState>();
    gameState.Enter(payload);
}

private TState ChangeState<TState>() where TState : class, IGameExitableState
{
    _activeState?.Exit();
    TState gameState = _stateFactory.CreateState<TState>();
    _activeState = gameState;
    return gameState;
}
```

`StateFactory` resolves states from the DI container, so every state receives its dependencies through constructor injection — no service locator calls inside state logic.

### Current state query

`GetCurrentState()` returns a `StateType` enum value, which lets any system check what phase the application is in without holding a reference to the machine's internals.

<!-- 📸 Screenshot: State machine transition diagram or GameInstance inspector showing active state -->

---

## Dependency Injection — Zenjex

Zenjex is covered in detail in its own article: **[Zenjex — DI Framework](Zenjex-EN)**.

Brief summary for architecture context: all services registered in `ProjectRootInstaller.InstallBindings()` are available globally via `RootContext`. `ZenjexBehaviour` components receive their dependencies automatically before `OnAwake()` runs. The two-phase bootstrap (`OnContainerReady` → `OnGameLaunched`) guarantees that even async-loaded objects are injected before they're used.

---

## Addressables & Asset Management

### AssetLoader

`AssetLoader` is the single gateway for all runtime asset operations. It wraps Unity Addressables with two layers of state:

- **`_completedHandles`** — caches `AsyncOperationHandle` by GUID/address after the first successful load. Subsequent calls to `LoadAsync<T>` with the same key return the cached result immediately, skipping the Addressables pipeline entirely.
- **`_calledHandles`** — tracks every handle that was ever requested. This is used during `Cleanup()` to release all in-flight and completed handles in a single pass.
- **`_instantiatedObjects`** — tracks handles returned by `InstantiateAsync`. `Cleanup()` calls `Addressables.ReleaseInstance()` on each, which both destroys the GameObject and releases the underlying bundle reference.

### API surface

```csharp
UniTask<T>         LoadAsync<T>(AssetReference assetReference)
UniTask<T>         LoadAsync<T>(string assetAddress)
UniTask<GameObject> InstantiateAsync(string address)
UniTask<GameObject> InstantiateAsync(string address, Transform parent)
UniTask<GameObject> InstantiateAsync(AssetReference assetReference)
UniTask<GameObject> InstantiateAsync(AssetReference assetReference, Transform parent)
T                  Load<T>(string path)   // synchronous Resources fallback
void               Cleanup()
```

### Pre-loading

`AssetsPreloader` is a service that runs at startup (inside `LoadProgressState`) and pre-warms a defined list of Addressable addresses before gameplay begins. This avoids hitches on first use for high-frequency assets like enemy prefabs and VFX.

### Address constants

All Addressable keys are defined as string constants in `AssetAddresses` static classes (one per feature domain). This eliminates string literals scattered across the codebase and makes address typos a compile-time error via refactoring tools.

<!-- 📸 Screenshot: Addressables Groups window showing asset organisation -->

---

## InstallerFactory & Bootstrap Sequence

`InstallerFactory` handles the very first moments of the application — before the DI container exists and before any `ZenjexBehaviour` is active.

### Two-routine design

The factory exposes two coroutine-based methods that must be called in order:

**1. `CreateLoadingScreenRoutine(onComplete)`**

Loads and instantiates the loading curtain prefab via Addressables. The curtain `GameObject` is marked `DontDestroyOnLoad`. The `ILoadScreen` component is passed back through `onComplete` so the caller can register it in the DI container *before* `GameInstance` is created.

**2. `CreateGameInstanceRoutine(onBeforeActivate, onComplete)`**

Loads the `GameInstance` prefab. Before calling `Instantiate`, it sets `prefab.SetActive(false)` — this prevents Unity from calling `Awake()` on any `ZenjexBehaviour` components before DI bindings are registered. The `onBeforeActivate` callback fires with the still-inactive instance, giving the caller a window to register remaining runtime bindings. Only then does `go.SetActive(true)` fire, triggering all `Awake()` calls with a fully populated container.

```
CreateLoadingScreenRoutine()
    │  Addressables.LoadAsync → Instantiate → DontDestroyOnLoad
    │  onComplete(ILoadScreen) → register in container
    ▼
CreateGameInstanceRoutine()
    │  Addressables.LoadAsync → prefab.SetActive(false) → Instantiate
    │  onBeforeActivate(instance) → register runtime bindings
    │  go.SetActive(true) → ZenjexBehaviour.Awake() fires
    ▼
GameInstance.Awake()
    │  IGameStateMachine resolved → EnterState<BootstrapperState>()
```

### Why deactivate the prefab

If `GameInstance` were instantiated while active, Unity would call `Awake()` on every component immediately. Components that use `[Zenjex]` fields in their `Awake()` would find `null` because the container hasn't registered those bindings yet. Deactivating the prefab temporarily breaks the Awake chain and gives the bootstrap code a safe window to finish wiring.

<!-- 📸 Screenshot: ProjectRootInstaller component in the scene hierarchy, or the GameInstance prefab in the Project window -->
