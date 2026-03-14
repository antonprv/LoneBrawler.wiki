[🇬🇧 English](Save-System-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Save-System-RU)

# Save System

## Table of Contents
- [Overview](#overview)
- [GameProgress — the data model](#gameprogress--the-data-model)
- [SaveLoadService](#saveloadservice)
- [IProgressReader / IProgressWriter](#iprogressreader--iprogresswriter)
- [Live Progress Sync](#live-progress-sync)
- [Serialisable Collections](#serialisable-collections)
- [Custom Vector Types](#custom-vector-types)

---

## Overview

The save system is built around a single serialisable root object (`GameProgress`) that aggregates all runtime mutable state. Serialisation uses Newtonsoft Json.NET. Storage is `PlayerPrefs` for local saves and Yandex cloud API for cloud saves (when enabled). Every component that owns persistent state implements `IProgressReader` and/or `IProgressWriter` — the save service collects all writers registered in `GameFactory.ProgressWriters` and calls them in one pass.

---

## GameProgress — the data model

```csharp
[Serializable]
public sealed class GameProgress
{
    public long SaveTimeUTC;
    public WorldData PlayerWorldData;
    public PLayerState PLayerState;
    public PlayerStats PlayerStats;
    public EnemiesKilled EnemiesKilled;
    public SoulsCollected SoulsCollected;
    public BuffsRegistry BuffsRegistry;
    public InventorySaveData Inventory;
}
```

### Domain sections

**`WorldData`** — holds `TransformOnLevel` (the player's last position, rotation, and the scene name) plus `LastTeleportUniqueName` and `LastTeleportTimeUTC`. `IsValid()` returns `false` if `TransformOnLevel` was never written (initial save state), preventing a teleport-based spawn before the player has ever moved.

**`PLayerState`** — `MaxHealth` and `CurrentHealth`. Initialised from `IPlayerDataSubervice` on new game. `IsValid()` returns `false` if both values are zero (default-constructed, never populated).

**`PlayerStats`** — `MovementSpeed`, `RotationSpeed`, `Damage`, `Range`, `Radius`, `MaxEnemiesHit`. These are the *modified* values — if the player has active Constant buffs, the multiplied values are stored here, not the base values. This is intentional: restoring a Constant buff must not re-apply the multiplier.

**`EnemiesKilled`** — contains `HashSetData<string> ClearedSpawners`. When an enemy spawner's enemies are all dead, the spawner's unique ID is added here. On next load, the spawner reads `ReadProgress` and skips spawning if its ID is in the set.

**`SoulsCollected`** — `Amount` (current balance) and `DictionaryData<string, Vector3> LeftSpawners` (spawner IDs to positions for souls that have been dropped but not yet collected).

**`BuffsRegistry`** — `List<BuffSaveEntry>`, where each entry holds `ClassName`, `ActivationType`, `State`, and `RemainingDuration`. See [Buff System](Buff-System-EN) for restore details.

**`InventorySaveData`** — two `List<InventorySlotData>` (main inventory + hotbar) and `SelectedHotbarIndex`. Each `InventorySlotData` holds `BuffClassName` and `Count`.

### Validation guards

Each section implements `IsValid()`. `GameProgress` itself exposes composite guards:

```csharp
public bool IsWorldDataValid()   => PlayerWorldData != null && PlayerWorldData.IsValid();
public bool IsPlayerStatsValid() => PlayerStats != null && PlayerStats.IsValid();
public bool IsPlayerDataValid()  => PLayerState != null && PLayerState.IsValid();
```

`LoadProgressState` calls these to decide whether to load the save or create a fresh `GameProgress`.

---

## SaveLoadService

`SaveLoadService` is the central coordinator for saving and loading. It receives all necessary services via constructor injection.

### `SaveProgress(bool isInitial, bool skipUTC)`

```csharp
public void SaveProgress(bool isInitial = false, bool skipUTC = false)
{
    if (!isInitial)
    {
        foreach (IProgressWriter writer in _gameFactory.ProgressWriters)
            writer?.WriteToProgress(_progressService.Progress);

        _buffTracker.WriteToProgress(_progressService.Progress);
        _progressService.Progress.Inventory = _inventoryService.GetSaveData();
    }

    if (!skipUTC)
        _progressService.Progress.SaveTimeUTC = isInitial ? 0 : _timeService.UtcNow.Ticks;

    _soundService.WriteToSettings(_progressService.SystemSettings);

    _playerPrefs.SetString(_progressService.ProgressKey,
        _progressService.Progress.ToSerialized());
    _playerPrefs.SetString(_progressService.SystemSettingsKey,
        _progressService.SystemSettings.ToSerialized());
    _playerPrefs.Save();
}
```

The `isInitial` flag is set to `true` only when starting a new game. In that case, the writer pass is skipped entirely — writing gameplay state from the *previous* session into a fresh `GameProgress` would corrupt the new game.

Sound settings (`SystemSettings`) are always saved regardless of `isInitial`, because volume preferences are session-independent.

### `LoadProgress()` and `LoadSettings()`

Both methods deserialise from `PlayerPrefs` and return `null` if the key is absent. The caller (`LoadProgressState`) is responsible for null-checking and constructing a default `GameProgress` if needed.

---

## IProgressReader / IProgressWriter

These interfaces decouple the save system from individual gameplay components.

```csharp
public interface IProgressReader
{
    void ReadProgress(GameProgress progress);
}

public interface IProgressWriter
{
    void WriteToProgress(GameProgress progress);
}
```

Any component that needs to persist state implements one or both. `GameFactory` registers every component it creates that implements these interfaces into `ProgressReaders` and `ProgressWriters` lists.

### Flow on level load

```
LoadLevelState
    │
    ├── GameFactory.CreatePlayer() → registers PlayerHealth, PlayerMove into ProgressReaders/Writers
    ├── GameFactory.CreateEnemySpawners() → registers EnemyLootSpawner instances
    ├── GameFactory.CreateLevelTeleports() → no progress involvement
    │
    └── InformProgressReaders(GameProgress)
            │  calls ReadProgress() on every registered IProgressReader
            ▼
        PlayerHealth restores CurrentHealth / MaxHealth
        PlayerMove restores MovementSpeed / RotationSpeed
        EnemyLootSpawner checks ClearedSpawners → skips or spawns
        SoulsTrackerService restores souls amount
```

### Flow on save

```
SaveLoadService.SaveProgress()
    │
    └── foreach writer in GameFactory.ProgressWriters:
            writer.WriteToProgress(progress)
            │
        PlayerHealth writes CurrentHealth / MaxHealth → PLayerState
        PlayerMove writes MovementSpeed → PlayerStats
        PlayerHealth writes transform → WorldData  (via SaveComponent)
```

---

## Live Progress Sync

`LiveProgressSync` is a `ZenjexBehaviour` that manages automatic saves during gameplay.

### Autosave loop

```csharp
private IEnumerator SyncLoop()
{
    var interval = new WaitForSeconds(SyncIntervalSeconds); // 5 seconds
    while (true)
    {
        yield return interval;
        _saveLoad.SaveProgress();
    }
}
```

The loop is started by `GameLoopState.Enter()` and stopped by `GameLoopState.Exit()`. It does not run in the main menu scene — `StartSyncLoop()` checks `SceneManager.GetActiveScene().name` and returns early if it is the menu scene.

### Page unload save

```csharp
public void OnQuitGame()
{
    _saveLoad?.SaveProgress();
}
```

`OnQuitGame` is called by the Yandex Games SDK (YG plugin) when the browser tab closes or refreshes. It must be a public parameterless method — the SDK calls it by name via JavaScript interop. The save is synchronous to guarantee it completes before the page unloads.

---

## Serialisable Collections

Unity's built-in serialisation does not support `Dictionary<K,V>` or `HashSet<T>`. The project provides custom serialisable replacements.

### DictionaryData\<TKey, TValue\>

Extends `Dictionary<K,V>` and implements `ISerializationCallbackReceiver`:

```csharp
[SerializeField] private List<TKey>   keyData   = new();
[SerializeField] private List<TValue> valueData = new();

public void OnBeforeSerialize()  => SynchronizeListsWithDictionary();
public void OnAfterDeserialize() => RebuildDictionaryFromSerializedData();
```

`RebuildDictionaryFromSerializedData` uses `Mathf.Min(keyData.Count, valueData.Count)` to guard against mismatched list lengths (which can happen after an Undo in the Editor), and skips null or default keys. `ForceSerialization()` is provided for Editor code that modifies the dictionary manually and needs to sync the lists immediately.

### HashSetData\<T\>

Follows the same `ISerializationCallbackReceiver` pattern. The backing `List<T>` is deduplicated during `OnAfterDeserialize` to maintain set semantics even if the serialised data contains duplicates.

Both types have custom `PropertyDrawer` implementations so they render as standard Unity list fields in the Inspector rather than as raw unserialised objects.

---

## Custom Vector Types

Unity's `Vector3`, `Quaternion`, and `Transform` are not JSON-serialisable by default. The project defines serialisable counterparts:

| Custom type | Unity equivalent | Notes |
|---|---|---|
| `Vector3Data` | `Vector3` | `x`, `y`, `z` fields; `ToVector3()` / `FromVector3()` extensions |
| `QuatData` | `Quaternion` | `x`, `y`, `z`, `w`; `QuatComplex` handles slerp math |
| `TransformData` | position + rotation + scale | Used in `PlayerWorldData` |
| `Coordinates` | position + rotation (no scale) | Used in `LevelStaticData` spawner positions |

All four have `PropertyDrawer` implementations that render them identically to Unity's native field widgets in the Inspector. Conversion extensions (`UnityConversionExtensions`) provide `ToTransformData()`, `ToCoordinates()`, etc.

<!-- 📸 Screenshot: PlayerPrefs save data viewed in browser dev tools, showing the JSON structure -->
