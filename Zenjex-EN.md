[🇬🇧 English](Zenjex-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Zenjex-RU)

# Zenjex — DI Framework

> GitHub: [antonprv/Zenjex](https://github.com/antonprv/Zenjex) · Docs: [antonprv.github.io/zenjex-website](https://antonprv.github.io/zenjex-website/docs.html)

## Table of Contents
- [What is Zenjex](#what-is-zenjex)
- [Core Concepts](#core-concepts)
- [Injection Passes](#injection-passes)
- [ZenjexBehaviour](#zenjexbehaviour)
- [Binding API](#binding-api)
- [Scene-Scoped Containers](#scene-scoped-containers)
- [IInitializable](#iinitializable)
- [Runtime Instantiation](#runtime-instantiation)
- [Editor Debugger](#editor-debugger)
- [Execution Order Reference](#execution-order-reference)

---

## What is Zenjex

Zenjex is a custom DI framework written from scratch for this project and subsequently open-sourced. It provides a **Zenject-compatible API** layered on top of the **Reflex** container, adding Unity-specific injection mechanics that Reflex does not offer natively:

- Attribute-based field/property/method injection via `[Zenjex]`
- Three-pass automatic scene injection with deduplication
- `ZenjexBehaviour` base class for guaranteed pre-`Awake` injection
- `IInitializable` lifecycle hook
- `ZenjexSceneContext` for scene-scoped sub-containers
- A built-in editor debugger window

The framework ships as a separate Unity package and is reused across projects.

---

## Core Concepts

### The `[Zenjex]` attribute

Mark any private readonly field, property, or method with `[Zenjex]` to request injection:

```csharp
public class PlayerMove : ZenjexBehaviour
{
    [Zenjex] private readonly IInputService _input;
    [Zenjex] private readonly ITimeService _time;
    [Zenjex] private readonly IPlayerDataSubervice _playerData;

    protected override void OnAwake()
    {
        // _input, _time, _playerData are all injected here
    }
}
```

`ZenjexInjector` caches the reflection result per type in a `Dictionary<Type, TypeZenjexInfo>`, so the `GetFields` / `GetProperties` / `GetMethods` scan runs only once per type across the application's lifetime.

### RootContext

`RootContext` is a static façade over `ProjectRootInstaller.RootContainer`. It exposes three members:

```csharp
RootContext.Runtime      // the live Container — use for post-init bindings
RootContext.HasInstance  // safe guard before resolving
RootContext.Resolve<T>() // typed resolve
RootContext.Resolve(Type) // untyped resolve (used by ZenjexInjector internally)
```

---

## Injection Passes

`ZenjexRunner` subscribes to three events at `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]` and manages all scene-level injection automatically.

### Pass 1 — `OnContainerReady`

Fires **synchronously inside `ProjectRootInstaller.Awake()`** at `ExecutionOrder -280`. By the time any other `Awake()` in the scene runs (execution order > -280), `ZenjexRunner.OnContainerReady` has already walked every root `GameObject` in every loaded scene and injected all `[Zenjex]`-marked members.

This is the most common and cleanest injection path.

### Pass 2 — `OnGameLaunched`

Fires **after `InstallGameInstanceRoutine()` completes** and `LaunchGame()` has been called. Used for objects that depend on bindings added during async setup — for example, services that are registered only after Addressables finish loading.

### Pass 3 — `SceneManager.sceneLoaded`

Fires for **scenes loaded additively after launch**. Because Unity has already called `Awake()` on those scene's `MonoBehaviour`s by the time this event fires, injection happens *after* `Awake()`. `ZenjexRunner` emits a `ZNX-LATE` warning in the console for any such component, guiding the developer to switch to `ZenjexBehaviour` for guaranteed timing.

### Deduplication

Every injected instance is recorded by `GetInstanceID()` in a `HashSet<int>`. Before injecting, `ZenjexRunner` checks the set — if the ID is present, the object is skipped. `ZenjexBehaviour.Awake()` calls `ZenjexRunner.MarkInjected(this)` to pre-register itself, so it is never processed again by any pass.

```
Pass 1 injects:  Component A (plain MonoBehaviour)
ZenjexBehaviour.Awake injects: Component B → MarkInjected(B)
Pass 2 injects:  Component C (depends on late binding)
                 Component B → skipped (already in HashSet)
Pass 3 injects:  Component D (additive scene) → ZNX-LATE warning
```

---

## ZenjexBehaviour

`ZenjexBehaviour` is the recommended base class for any `MonoBehaviour` that uses `[Zenjex]` injection. It runs at `ExecutionOrder -100` (later than `ProjectRootInstaller` at -280, but earlier than default 0), so the container is always ready.

```csharp
[DefaultExecutionOrder(-100)]
public abstract class ZenjexBehaviour : MonoBehaviour
{
    private void Awake()
    {
        if (RootContext.HasInstance)
        {
            ZenjexInjector.Inject(this);
            ZenjexRunner.MarkInjected(this);
        }
        OnAwake();
    }

    protected virtual void OnAwake() { }
}
```

**Override `OnAwake()` instead of `Awake()`** — by the time `OnAwake()` runs, every `[Zenjex]` field is guaranteed to be non-null.

For plain `MonoBehaviour` classes (not inheriting `ZenjexBehaviour`), Pass 1 covers injection if the component is in the scene at startup. For dynamically instantiated plain `MonoBehaviour`s, call `ZenjexRunner.InjectGameObject(go)` manually.

---

## Binding API

Bindings are registered in `ProjectRootInstaller.InstallBindings(ContainerBuilder builder)` via the fluent `BindingBuilder<T>`.

### Basic type binding

```csharp
// Interface → concrete type, lazy singleton
builder.Bind<ISaveLoadService>()
       .To<SaveLoadService>()
       .AsSingle();

// Eager singleton (created immediately when container builds)
builder.Bind<IGameStateMachine>()
       .To<GameStateMachine>()
       .BindInterfacesAndSelf()
       .AsEagerSingleton();
```

### Instance binding

```csharp
var config = Resources.Load<GameConfig>("GameConfig");
builder.Bind<GameConfig>()
       .FromInstance(config)
       .AsSingle();
```

### Prefab-based MonoBehaviour singleton

```csharp
builder.Bind<CameraFollow>()
       .BindInterfacesAndSelf()
       .FromComponentInNewPrefab(cameraFollowPrefab)
       .WithGameObjectName("Camera")
       .UnderTransformGroup("Infrastructure")
       .NonLazy();
```

`UnderTransformGroup` creates a named parent `GameObject` and parents the instantiated prefab under it, keeping the scene hierarchy organised.

### Constructor with mixed arguments

Some services need both container-resolved dependencies and explicit values (for example, a reference to a spawned prefab). `WithArguments` passes explicit values; the remaining constructor parameters are resolved from the container:

```csharp
builder.Bind<InputService>()
       .BindInterfacesAndSelf()
       .WithArguments(playerInput, cinemachineProvider)
       .AsSingle();
```

### Scoped bindings

`CopyIntoDirectSubContainers()` marks a binding as scoped — each scene sub-container (created by `SceneInstaller`) gets its own instance:

```csharp
builder.Bind<LevelProgressWatcher>()
       .BindInterfacesAndSelf()
       .CopyIntoDirectSubContainers()
       .AsSingle(); // scoped singleton per sub-container
```

### Lifetime reference

| Method | Lifetime | Resolution |
|---|---|---|
| `AsSingle()` / `AsSingleton()` | Singleton | Lazy |
| `NonLazy()` / `AsEagerSingleton()` | Singleton | Eager |
| `AsTransient()` | Transient | Lazy (new instance per resolve) |
| `CopyIntoDirectSubContainers().AsSingle()` | Scoped | Lazy per sub-container |

### Post-init runtime binding

After the container is built, `RootContext.Runtime` gives direct access for registering values discovered at runtime:

```csharp
// Inside InstallGameInstanceRoutine, after Addressables load:
RootContext.Runtime.RegisterValue(loadedConfig, new[] { typeof(ILevelConfig) });
```

---

## Scene-Scoped Containers

`ZenjexSceneContext` maintains a dictionary of `Container` instances keyed by `Scene.handle`. `SceneInstaller` — a `MonoBehaviour` placed in each gameplay scene — builds a sub-container inheriting from the root container and registers it:

```csharp
// From any global service or state machine state:
var sceneContainer = ZenjexSceneContext.GetActive();
var watcher = sceneContainer.Resolve<LevelProgressWatcher>();

// Or directly:
ZenjexSceneContext.Resolve<LevelProgressWatcher>();
```

When a scene is unloaded, `SceneInstaller.OnDestroy()` calls `ZenjexSceneContext.Unregister(scene)`, disposing the sub-container and releasing all scoped instances.

---

## IInitializable

Services that need to run code after all dependencies are injected but before `LaunchGame()` implement `IInitializable`:

```csharp
public class GameStateMachine : IInitializable
{
    private readonly StateFactory _stateFactory;

    public GameStateMachine(StateFactory stateFactory) =>
        _stateFactory = stateFactory;

    public void Initialize() => EnterState<BootstrapperState>();
}
```

To be discovered, the service **must expose `IInitializable` as a contract**:

```csharp
builder.Bind<GameStateMachine>()
       .BindInterfacesAndSelf() // registers IInitializable, IGameStateMachine, GameStateMachine
       .AsEagerSingleton();
```

`ProjectRootInstaller` calls `container.All<IInitializable>()` and iterates, calling `Initialize()` on each. Execution order within the group is determined by registration order.

---

## Runtime Instantiation

For `GameObject`s created after launch via `Instantiate()`, call `ZenjexRunner.InjectGameObject(go)` immediately after instantiation:

```csharp
var enemy = Object.Instantiate(enemyPrefab);
ZenjexRunner.InjectGameObject(enemy);
```

This walks all `MonoBehaviour` components in the hierarchy (including inactive ones) and injects any that have `[Zenjex]` members. Components that already have an entry in the `_injected` set are skipped. `GameFactory` — the central object factory — calls this internally after every `InstantiateAsync` call, so individual systems don't need to call it manually.

---

## Editor Debugger

Open via **Window → Analysis → Reflex Debugger**.

The window has two tabs:

**Reflex tab** — shows a tree view of all bindings in the root container, filterable by type name. Useful for verifying that a service is registered under the expected interface.

**Zenjex tab** — shows a table of every injected object, with columns for type name, `GameObject` name, scene, injection pass, and a flag for late injection. A search field filters both the type list on the left and the injection records on the right. `ZNX-LATE` records are highlighted, making it easy to find components that need to be converted to `ZenjexBehaviour`.

<!-- 📸 Screenshot: Reflex Debugger window open on the Zenjex tab, showing injection records -->
