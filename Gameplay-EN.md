[🇬🇧 English](Gameplay-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Gameplay-RU)

# Gameplay Systems

## Table of Contents
- [Player](#player)
- [Enemy AI](#enemy-ai)
- [Souls System](#souls-system)
- [Level Teleportation](#level-teleportation)

---

## Player

The player character is not a monolithic component — it is assembled from discrete, single-responsibility `MonoBehaviour`s, each implementing one or more domain interfaces.

### Component breakdown

| Component | Interface(s) | Responsibility |
|---|---|---|
| `PlayerMove` | `IMovableAgent`, `IProgressReader`, `IProgressWriter` | CharacterController-based movement, rotation, speed multiplier API |
| `PlayerHealth` | `IHealth`, `IProgressReader`, `IProgressWriter` | HP tracking, `TakeDamage`, `Heal`, damage modifier API |
| `PlayerDeath` | `IDeath` | Triggers death animation, waits `DeathDelay`, hands off to `MainMenuState` |
| `PlayerAnimator` | `IAnimator`, `IAnimationStateReader` | Drives the Animator Controller based on movement and state |
| `PlayerBuffConsumer` | `IBuffConsumer`, `IBuffReceiver` | Bridges the hotbar selection to `BuffTrackerService.GetPlayerBuffs()` |

### Initialisation from save

On level load, `GameFactory.CreatePlayer()` instantiates the player prefab and calls `InformProgressReaders()` — this pushes the current `GameProgress` to every `IProgressReader`, including `PlayerMove` and `PlayerHealth`. Stats are read from `PlayerStats` in the save, so the player's speed, damage, and health on load are exactly what they were at the last save point.

### Damage modifier API (`PlayerHealth`)

`PlayerHealth` exposes `ApplyDamageModifier(float modifier)` and `RemoveDamageModifier(float modifier)` so `RageBuff` can reduce incoming damage without storing a separate multiplier outside the health component. The modifier is applied multiplicatively before `TakeDamage` subtracts from current HP.

### Speed multiplier API (`PlayerMove`)

`PlayerMove` exposes `ApplySpeedMultiplier(float multiplier)` and `RemoveSpeedMultiplier(float multiplier)` used by `SpeedBuff`. Multipliers stack multiplicatively and are tracked in a list so multiple speed-affecting systems do not conflict.

<!-- 📸 Screenshot: Player component hierarchy in the inspector -->

---

## Enemy AI

### Component breakdown

| Component | Interface(s) | Responsibility |
|---|---|---|
| `Aggro` | `IAggro` | Proximity detection via `TriggerObserver`, delayed deaggro |
| `EnemyMovement` | `IMovableAgent` | NavMeshAgent-based pathfinding toward player |
| `EnemyHealth` | `IHealth` | HP tracking with `IEnemyStaticDataReceiver` for config |
| `EnemyDeath` | `IEnemyDeath` | Death animation, delay, then despawn + loot drop |
| `EnemyAttacker` | `IEnemyAttacker` | Attack cooldown management, delegating to `IAttackBehaviour` |
| `EnemyAnimator` | `IAnimator` | Animator Controller driven by movement and combat state |
| `EnemyLootSpawner` | `ILootSpawner`, `IProgressReader`, `IProgressWriter` | Manages whether this spawner's loot has already been collected |

### Aggro system

`Aggro` uses a `TriggerObserver` child component to detect when the player enters or exits the aggro zone. On trigger enter it immediately calls `IMovableAgent.ContinueFollowing()`. On trigger exit it starts a `followDelay` coroutine — the enemy does not stop immediately but waits a short time, giving the player a chance to re-enter the zone without a jarring stop. Deaggro only happens if the player is still outside at the end of the delay.

`Aggro` can be `Activate()`d and `Deactivate()`d independently, allowing spawner logic to disable aggro before the enemy is fully initialised.

### Attack behaviour

The attack is decoupled behind `IAttackBehaviour`. Two implementations exist:

- **`MeleeAttackBehaviour`** — checks `ICheckAttackRange`, waits for the attack animation window, then calls damage on all targets within `AttackRadius` up to `MaxEnemiesHit`.
- **`ProjectileAttackBehaviour`** — spawns a projectile from an object pool (`IProjectilePool`) at the attack trigger frame, with optional VFX from `IVfxPool`.

The concrete implementation is selected per enemy in `EnemyStaticData` via `EnemyAttackType` enum, so no enemy class needs to know which attack mode it uses.

### Object pooling

`ProjectilePool` and `VfxPool` are pre-warmed at level load and managed through `IProjectilePool` / `IVfxPool` interfaces. Returning an object to the pool disables its `GameObject` rather than destroying it; acquiring one re-enables it and resets its state.

### Enemy static data

All tuning values live in `EnemyStaticData` ScriptableObjects: `MaxHealth`, `AttackDamage`, `AttackRange`, `AttackRadius`, `AttackCooldown`, `MovementSpeed`, `DisappearDelay`, `EnemyTypeId`, `EnemyAttackType`. These are loaded at spawn time via `StaticDataService` — enemy prefabs carry no hardcoded values.

<!-- 📸 Screenshot: Enemy aggro zone gizmo in scene view, or EnemyStaticData inspector -->

---

## Souls System

`SoulsTrackerService` is the authoritative source for the souls balance during a play session.

### Reactive balance

```csharp
public ReadOnlyReactiveProperty<int> SoulsRP { get; }
```

The HUD and shop UI subscribe to `SoulsRP` via R3. Changes propagate immediately without polling or event wiring in individual UI classes.

### Atomic spend

```csharp
public bool TrySpendSouls(int amount)
{
    int current = _progressService.Progress.SoulsCollected.Amount;
    if (current < amount) return false;

    _progressService.Progress.SoulsCollected.Amount -= amount;
    _soulsRP.Value = _progressService.Progress.SoulsCollected.Amount;
    return true;
}
```

The check and deduct happen in the same method call. If the balance is insufficient, `false` is returned and no state is changed. The caller (shop, ability purchase) must handle the `false` case explicitly — there is no silent partial deduction.

### Persistence

`SoulsCollected.Amount` is part of `GameProgress` and is serialised on every save. `SoulsTrackerService.ReadProgress()` restores `_soulsRP.Value` on load, so the reactive property is immediately in sync with the save file.

<!-- 📸 Screenshot: Souls counter in HUD updating after enemy kill -->

---

## Level Teleportation

`LevelTeleportTrigger` is placed in the scene by `GameFactory` based on `LevelTeleportData` from `LevelStaticData`. It is a trigger collider that fires on player contact.

### Trigger sequence

```
Player enters BoxCollider trigger
    │
    ▼  (one-shot guard: _triggered = true prevents double-fire)
UpdateLastTeleportName()  → writes uniqueName to WorldData
UpdateLastTeleportTime()  → writes DateTime.UtcNow.Ticks to WorldData
SaveProgress()            → full save via SaveComponent
LoadLevel(levelKey)       → GameStateMachine.EnterState<LoadLevelState, string>(levelKey)
```

### Spawn point restoration

When `LoadLevelState` loads the destination scene, it reads `WorldData.LastTeleportUniqueName` to find the matching `TeleportEnterMarker` in the new scene. The player is spawned at that marker's position. If no matching marker is found (first visit or corrupted data), the player spawns at the default `PlayerStartCoordinates` from `LevelStaticData`.

### UTC timestamp

`LastTeleportTimeUTC` stores `DateTime.UtcNow.Ticks` rather than a floating-point seconds value. Ticks are platform-independent and survive any timezone changes between sessions. The timestamp is currently used for analytics and future features (e.g. cooldown-based teleports).

<!-- 📸 Screenshot: LevelTeleportTrigger collider in scene view, and the matching TeleportEnterMarker in the destination scene -->
