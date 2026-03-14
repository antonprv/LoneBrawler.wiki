[🇬🇧 English](Buff-System-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Buff-System-RU)

# Buff System

## Table of Contents
- [Overview](#overview)
- [BuffBase — the base class](#buffbase--the-base-class)
- [Activation Types](#activation-types)
- [Concrete Buff Implementations](#concrete-buff-implementations)
- [Visual Effects](#visual-effects)
- [BuffTrackerService](#bufftrackerservice)
- [Save & Restore](#save--restore)
- [BuffFactory](#bufffactory)
- [Adding a New Buff](#adding-a-new-buff)

---

## Overview

Buffs in Lone Brawler are plain C# classes — not `MonoBehaviour`s — that apply temporary or permanent modifications to the player. The system is split into three layers:

1. **`BuffBase`** — abstract base class containing all shared logic: lifecycle management, VFX loading, save/restore hooks, reactive state property.
2. **Concrete buff classes** — subclasses that override one or more virtual hooks to implement specific gameplay effects.
3. **`BuffTrackerService`** — infrastructure service that owns all active buff instances, bridges the gameplay layer to the save system, and handles restore on load.

---

## BuffBase — the base class

`BuffBase` is not a `MonoBehaviour`. It receives its dependencies through constructor injection and holds protected references to `BuffOwner` (the player `GameObject`) and `BuffOwnerTransform`.

### Reactive state

```csharp
public ReadOnlyReactiveProperty<BuffState> BuffStateRP => _buffStateRP;
```

`BuffState` is an enum: `Passive`, `Active`, `Disabled`. Any UI element or system can subscribe to `BuffStateRP` without polling. The hotbar slot view, for example, subscribes to know when to grey out the icon.

### Constructor guard

The constructor throws `InvalidOperationException` if:
- `buffStaticData.Class == BuffClassName.None` — unregistered buff
- `buffStaticData.Class == BuffClassName.BuffBase` — direct instantiation of the abstract base

This catches misconfigured ScriptableObjects at runtime rather than producing silent incorrect behaviour.

### Duration tracking

`_buffDuration` counts down during Duration-buff tick loops. `RemainingDuration` is public (read-only) so `BuffTrackerService` can snapshot it into `BuffSaveEntry` at save time. `SetRemainingDuration(float)` is used by the restore path to fast-forward the timer to where it was when the game was saved.

---

## Activation Types

Three activation modes are defined by `BuffActivationType`:

### Burst

One-shot activation. `BurstActivation()` is called once; the buff immediately transitions to `Disabled`. Use for instant effects like a healing potion.

```csharp
// In HealthPotionBuff:
protected override void BurstActivation()
{
    _playerHealth.Heal(_healAmount);
    SpawnAndFadeEffectAsync().Forget();
}
```

VFX for burst buffs is spawned and then instructed to `TriggerStop()` immediately — the particle system fades itself out and the `GameObject` is destroyed when the `OnStopped` observable fires.

### Constant

Applied once and stays active permanently. `ConstantActivation()` mutates the player stat directly (e.g. `_playerAttack.Damage *= _damageMultiplier`) and spawns a persistent VFX. The stat change is written into `PlayerStats` at save time, so on restore the number is already correct.

```csharp
// In DamageBuff:
protected override void ConstantActivation()
{
    _playerAttack.Damage *= _damageMultiplier;
    SpawnEffectAsync(BuffOwnerTransform, ...).Forget();
}

// Called on restore — stat already applied, only visuals needed:
protected override void OnConstantRestored()
{
    SpawnEffectAsync(BuffOwnerTransform).Forget();
}
```

### Duration

Runs a coroutine tick loop for `TotalDuration` seconds. Three virtual hooks fire during the loop:

| Hook | When |
|---|---|
| `OnDurationStarted()` | Once, before the first tick — apply effects, spawn VFX |
| `OnDurationTick()` | Every frame while active — apply per-frame effects (e.g. heal per second) |
| `OnDurationEnded()` | Once, when time runs out — revert effects, trigger VFX fade |

The tick loop runs via `ICoroutineRunner` (the `GameInstance` `MonoBehaviour`), so it survives scene transitions without being tied to a scene-owned object.

---

## Concrete Buff Implementations

### `HealthPotionBuff` *(Burst)*
Reads `HealAmount` and `EffectLifetime` parameters from `BuffStaticData`. Heals the player for `HealAmount` instantly. Spawns VFX, triggers its `IParticleSmoothFade.TriggerStop()`, and destroys the effect once `OnStopped` fires (or after `EffectLifetime` seconds if `IParticleSmoothFade` is not present on the prefab).

### `DamageBuff` *(Constant)*
Reads `DamageMultiplier`. Multiplies `PlayerAttack.Damage` in `ConstantActivation()`. On restore, only respawns the VFX since the multiplied damage value is already in `PlayerStats`.

### `HealthBuff` *(Constant)*
Reads `MaxHealthBonus`. Increases the player's maximum health via `PlayerHealth`. No VFX.

### `SpeedBuff` *(Duration)*
Reads `SpeedMultiplier` and `FadeOutThreshold`. Applies `PlayerMove.ApplySpeedMultiplier()` in `OnDurationStarted()`, reverts it in `OnDurationEnded()`. In `OnDurationTick()`, checks whether `elapsed >= TotalDuration * (1 - FadeOutThreshold)` and triggers `IParticleSmoothFade.TriggerStop()` once when the threshold is crossed.

### `RegenBuff` *(Duration)*
Reads `HealPerSecond` and `FadeOutThreshold`. Calls `PlayerHealth.Heal(HealPerSecond * Time.UnscaledDeltaTime)` every tick. Uses the same fade threshold pattern as `SpeedBuff`.

### `RageBuff` *(Duration)*
Reads `IncomingDamageModifier`, `OutgoingDamageMultiplier`, and `FadeOutThreshold`. Reduces incoming damage via `PlayerHealth.ApplyDamageModifier()` and multiplies outgoing damage via `PlayerAttack.Damage`. Both modifications are reverted in `OnDurationEnded()`.

---

## Visual Effects

All VFX loading goes through `BuffBase.SpawnEffectAsync()`:

```csharp
protected async UniTask SpawnEffectAsync(Transform parent = null, CancellationToken ct = default)
{
    if (_buffStaticData.BuffEffectPrefab == null || string.IsNullOrEmpty(...AssetGUID))
        return;

    DestroyEffect(); // prevent stacking — destroy previous before spawning new
    SpawnedEffect = await _assetLoader.InstantiateAsync(_buffStaticData.BuffEffectPrefab, parent);
}
```

The prefab reference is an `AssetReference` in `BuffStaticData`, so effects are loaded on demand via Addressables and not resident in memory until a buff is activated. `DestroyEffect()` releases the Addressables handle and destroys the `GameObject` in one call.

`IParticleSmoothFade` is a custom interface on VFX prefabs that exposes `TriggerStop()` and `Observable<Unit> OnStopped`. Duration and burst buffs use this to start the particle system's fade-out at the right moment rather than destroying it abruptly.

---

## BuffTrackerService

`BuffTrackerService` is the single owner of all active buff instances during a play session.

### Registry

Internally it holds `Dictionary<BuffClassName, List<BuffBase>>`. A buff class can have multiple instances (the player could theoretically apply the same buff twice), so each key maps to a list.

### Public API

```csharp
void AddBuff(BuffBase buff, BuffClassName className)
void RemoveBuff(BuffBase buff, BuffClassName className)
IReadOnlyList<BuffBase> GetPlayerBuffs(BuffClassName className)
void Cleanup()          // full reset — called on level load
void CleanupActiveBuffs() // calls Cleanup() on each live instance
```

`Cleanup()` is called at the start of `ReadProgress()` to discard all instances pointing to the previous scene's player object, preventing stale entries from being picked up when buffs are restored.

---

## Save & Restore

### Saving (`WriteToProgress`)

Called by `SaveLoadService` as part of the general save pass. Iterates `_playerBuffs` and writes a `BuffSaveEntry` snapshot for each active buff:

```csharp
playerProgress.BuffsRegistry.PlayerBuffs.Add(new BuffSaveEntry
{
    ClassName = className,
    ActivationType = buff.ActivationType,
    State = state,
    RemainingDuration = buff.RemainingDuration,
});
```

Buffs in `Disabled` state (Burst buffs that have already fired) are skipped — they carry no meaningful state to restore.

### Restoring (`ReadProgress`)

Called after the player `GameObject` is spawned (so `IPlayerReader.GetPlayer()` returns a valid reference). Takes a snapshot of the entries list to avoid `InvalidOperationException` if `WriteToProgress` is called mid-iteration.

For each entry:

| ActivationType | Restore action |
|---|---|
| `Duration` | `buff.SetRemainingDuration(entry.RemainingDuration)` → `buff.Activate()` |
| `Constant` | `buff.RestoreConstantBuff()` (marks Active, calls `OnConstantRestored()` for visuals) |
| `Burst` | Skipped (already Disabled in any valid save) |
| `Passive` | Registered in tracker but not activated — player hasn't used it yet |

Constant buffs do **not** re-apply stat effects on restore. The numbers are already baked into `PlayerStats` from the save; re-applying would double the modifier.

---

## BuffFactory

`BuffFactory` (implementing `IBuffFactory`) creates concrete buff instances from a `BuffClassName` enum value. It resolves the `BuffStaticData` from `StaticDataService`, then calls `new ConcreteBuffType(...)` with all necessary dependencies injected from the DI container.

This is the only place where the mapping between `BuffClassName` and a concrete C# class lives. Adding a new buff requires registering it in `BuffFactory` — there is no reflection-based auto-discovery.

---

## Adding a New Buff

1. **Create the ScriptableObject config** — create a new `BuffStaticData` asset, assign a unique `BuffClassName` enum value, set `ActivationType`, duration, and parameter values (using the `BuffParameters` list for named float values).
2. **Add the enum value** to `BuffClassName` and `BuffActivationType` if needed.
3. **Create the C# class** — inherit `BuffBase`, override the appropriate hooks (`BurstActivation`, `ConstantActivation`, or `OnDurationStarted` / `OnDurationTick` / `OnDurationEnded`).
4. **Register in `BuffFactory`** — add a `case BuffClassName.YourBuff:` that constructs the new class.
5. **Add the icon** to the `BuffStaticData` asset as an `AssetReference<Sprite>`.
6. **Optionally create a VFX prefab** implementing `IParticleSmoothFade` and assign it to `BuffEffectPrefab` in the config.

<!-- 📸 Screenshot: BuffStaticData inspector showing parameters list, and a hotbar with active buff icons -->
