[🇬🇧 English](Gameplay-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Gameplay-RU)

# Геймплейные системы

## Содержание
- [Персонаж игрока](#персонаж-игрока)
- [ИИ противников](#ии-противников)
- [Система душ](#система-душ)
- [Телепортация между уровнями](#телепортация-между-уровнями)

---

## Персонаж игрока

Персонаж игрока — не монолитный компонент, а набор дискретных `MonoBehaviour`-классов с единственной ответственностью, каждый реализует один или несколько доменных интерфейсов.

### Разбивка компонентов

| Компонент | Интерфейс(ы) | Ответственность |
|---|---|---|
| `PlayerMove` | `IMovableAgent`, `IProgressReader`, `IProgressWriter` | Перемещение на CharacterController, вращение, API множителя скорости |
| `PlayerHealth` | `IHealth`, `IProgressReader`, `IProgressWriter` | Отслеживание HP, `TakeDamage`, `Heal`, API модификатора урона |
| `PlayerDeath` | `IDeath` | Запускает анимацию смерти, ждёт `DeathDelay`, передаёт управление `MainMenuState` |
| `PlayerAnimator` | `IAnimator`, `IAnimationStateReader` | Управляет Animator Controller на основе движения и состояния |
| `PlayerBuffConsumer` | `IBuffConsumer`, `IBuffReceiver` | Связывает выбор в хотбаре с `BuffTrackerService.GetPlayerBuffs()` |

### Инициализация из сейва

При загрузке уровня `GameFactory.CreatePlayer()` инстанциирует префаб игрока и вызывает `InformProgressReaders()` — это пушит текущий `GameProgress` во все `IProgressReader`, включая `PlayerMove` и `PlayerHealth`. Статы читаются из `PlayerStats` в сейве, поэтому скорость, урон и здоровье игрока при загрузке — именно те, что были в последней точке сохранения.

### API модификатора урона (`PlayerHealth`)

`PlayerHealth` предоставляет `ApplyDamageModifier(float modifier)` и `RemoveDamageModifier(float modifier)`, чтобы `RageBuff` мог снижать входящий урон без хранения отдельного множителя вне компонента здоровья. Модификатор применяется мультипликативно до вычитания из текущего HP в `TakeDamage`.

### API множителя скорости (`PlayerMove`)

`PlayerMove` предоставляет `ApplySpeedMultiplier(float multiplier)` и `RemoveSpeedMultiplier(float multiplier)`, используемые `SpeedBuff`. Множители стакаются мультипликативно и отслеживаются в списке, поэтому несколько систем, влияющих на скорость, не конфликтуют.

<!-- 📸 Скриншот: иерархия компонентов игрока в инспекторе -->

---

## ИИ противников

### Разбивка компонентов

| Компонент | Интерфейс(ы) | Ответственность |
|---|---|---|
| `Aggro` | `IAggro` | Детекция близости через `TriggerObserver`, задержанное де-аггро |
| `EnemyMovement` | `IMovableAgent` | NavMeshAgent-навигация к игроку |
| `EnemyHealth` | `IHealth` | Отслеживание HP с `IEnemyStaticDataReceiver` для конфига |
| `EnemyDeath` | `IEnemyDeath` | Анимация смерти, задержка, затем деспаун + дроп лута |
| `EnemyAttacker` | `IEnemyAttacker` | Управление кулдауном атаки, делегирование `IAttackBehaviour` |
| `EnemyAnimator` | `IAnimator` | Animator Controller, управляемый движением и боевым состоянием |
| `EnemyLootSpawner` | `ILootSpawner`, `IProgressReader`, `IProgressWriter` | Отслеживает, был ли уже собран лут этого спаунера |

### Система аггро

`Aggro` использует дочерний компонент `TriggerObserver` для детекции входа/выхода игрока из зоны аггро. При входе в триггер немедленно вызывает `IMovableAgent.ContinueFollowing()`. При выходе запускает корутин с `followDelay` — враг не останавливается мгновенно, а ждёт небольшое время, давая игроку возможность вернуться без рывкообразной остановки. Де-аггро происходит только если игрок всё ещё вне зоны по истечении задержки.

`Aggro` можно независимо `Activate()` и `Deactivate()`, позволяя логике спаунера отключать аггро до полной инициализации врага.

### Поведение атаки

Атака вынесена за интерфейс `IAttackBehaviour`. Существуют две реализации:

- **`MeleeAttackBehaviour`** — проверяет `ICheckAttackRange`, ждёт окна анимации атаки, затем наносит урон всем целям в `AttackRadius` до `MaxEnemiesHit`.
- **`ProjectileAttackBehaviour`** — спаунит снаряд из пула объектов (`IProjectilePool`) в кадре триггера атаки, с опциональным VFX из `IVfxPool`.

Конкретная реализация выбирается для каждого врага в `EnemyStaticData` через enum `EnemyAttackType` — ни один класс врага не должен знать, какой режим атаки использует.

### Пулинг объектов

`ProjectilePool` и `VfxPool` прогреваются при загрузке уровня и управляются через интерфейсы `IProjectilePool` / `IVfxPool`. Возврат объекта в пул отключает его `GameObject` вместо уничтожения; получение из пула включает его и сбрасывает состояние.

### Статичные данные врага

Все настроечные значения хранятся в ScriptableObject `EnemyStaticData`: `MaxHealth`, `AttackDamage`, `AttackRange`, `AttackRadius`, `AttackCooldown`, `MovementSpeed`, `DisappearDelay`, `EnemyTypeId`, `EnemyAttackType`. Загружаются при спауне через `StaticDataService` — в префабах врагов нет захардкоженных значений.

<!-- 📸 Скриншот: гизмо зоны аггро во вью сцены или инспектор EnemyStaticData -->

---

## Система душ

`SoulsTrackerService` — авторитетный источник баланса душ во время игровой сессии.

### Реактивный баланс

```csharp
public ReadOnlyReactiveProperty<int> SoulsRP { get; }
```

HUD и UI магазина подписываются на `SoulsRP` через R3. Изменения propagate мгновенно без поллинга или ручного связывания событий в отдельных UI-классах.

### Атомарное списание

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

Проверка и списание происходят в одном вызове метода. Если баланс недостаточен, возвращается `false` и состояние не изменяется. Вызывающий код (магазин, покупка способности) обязан явно обработать случай `false` — скрытого частичного списания нет.

### Персистентность

`SoulsCollected.Amount` является частью `GameProgress` и сериализуется при каждом сохранении. `SoulsTrackerService.ReadProgress()` восстанавливает `_soulsRP.Value` при загрузке, так что реактивное свойство сразу синхронизировано с файлом сохранения.

<!-- 📸 Скриншот: счётчик душ в HUD, обновляющийся после убийства врага -->

---

## Телепортация между уровнями

`LevelTeleportTrigger` размещается в сцене фабрикой `GameFactory` на основе `LevelTeleportData` из `LevelStaticData`. Это триггерный коллайдер, срабатывающий при контакте с игроком.

### Последовательность триггера

```
Игрок входит в BoxCollider триггер
    │
    ▼  (one-shot защита: _triggered = true предотвращает двойное срабатывание)
UpdateLastTeleportName()  → записывает uniqueName в WorldData
UpdateLastTeleportTime()  → записывает DateTime.UtcNow.Ticks в WorldData
SaveProgress()            → полное сохранение через SaveComponent
LoadLevel(levelKey)       → GameStateMachine.EnterState<LoadLevelState, string>(levelKey)
```

### Восстановление точки спауна

Когда `LoadLevelState` загружает сцену назначения, он читает `WorldData.LastTeleportUniqueName` для поиска совпадающего `TeleportEnterMarker` в новой сцене. Игрок спаунится в позиции этого маркера. Если совпадающий маркер не найден (первое посещение или повреждённые данные), игрок спаунится в дефолтных `PlayerStartCoordinates` из `LevelStaticData`.

### UTC-метка времени

`LastTeleportTimeUTC` хранит `DateTime.UtcNow.Ticks` вместо float-значения секунд. Ticks не зависят от платформы и переживают любые изменения часового пояса между сессиями. Метка времени используется для аналитики и будущих функций (например, телепорты с кулдауном).

<!-- 📸 Скриншот: коллайдер LevelTeleportTrigger во вью сцены и совпадающий TeleportEnterMarker в сцене назначения -->
