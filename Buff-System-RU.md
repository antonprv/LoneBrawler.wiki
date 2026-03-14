[🇬🇧 English](Buff-System-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Buff-System-RU)

# Система баффов

## Содержание
- [Обзор](#обзор)
- [BuffBase — базовый класс](#buffbase--базовый-класс)
- [Типы активации](#типы-активации)
- [Конкретные реализации баффов](#конкретные-реализации-баффов)
- [Визуальные эффекты](#визуальные-эффекты)
- [BuffTrackerService](#bufftrackerservice)
- [Сохранение и восстановление](#сохранение-и-восстановление)
- [BuffFactory](#bufffactory)
- [Добавление нового баффа](#добавление-нового-баффа)

---

## Обзор

Баффы в Lone Brawler - чистые C#-классы, не `MonoBehaviour`, которые применяют временные или постоянные модификации к игроку. Система разделена на три слоя:

1. **`BuffBase`** — абстрактный базовый класс, содержащий всю общую логику: управление жизненным циклом, загрузку VFX, хуки сохранения/восстановления, реактивное свойство состояния.
2. **Конкретные классы баффов** — подклассы, переопределяющие один или несколько виртуальных хуков для реализации конкретных игровых эффектов.
3. **`BuffTrackerService`** — инфраструктурный сервис, владеющий всеми активными инстансами баффов, связывающий геймплейный слой с системой сохранений и обрабатывающий восстановление при загрузке.

---

## BuffBase — базовый класс

`BuffBase` - не `MonoBehaviour`. Получает зависимости через конструкторную инъекцию и хранит защищённые ссылки на `BuffOwner` (GameObject игрока) и `BuffOwnerTransform`.

### Реактивное состояние

```csharp
public ReadOnlyReactiveProperty<BuffState> BuffStateRP => _buffStateRP;
```

`BuffState` — enum: `Passive`, `Active`, `Disabled`. Любой UI-элемент или система могут подписаться на `BuffStateRP` без поллинга. Например, слот хотбара подписывается, чтобы знать, когда серить иконку.

### Защита конструктора

Конструктор бросает `InvalidOperationException` если:
- `buffStaticData.Class == BuffClassName.None` — незарегистрированный бафф
- `buffStaticData.Class == BuffClassName.BuffBase` — прямое инстанцирование абстрактного базового класса

Это ловит неправильно сконфигурированные ScriptableObjects в рантайме, вместо молчаливого некорректного поведения.

### Отслеживание времени

`_buffDuration` убывает во время тик-цикла Duration-баффа. `RemainingDuration` публичен (только чтение), чтобы `BuffTrackerService` мог снапшотить его в `BuffSaveEntry` при сохранении. `SetRemainingDuration(float)` используется при восстановлении, чтобы перемотать таймер туда, где он был в момент сохранения.

---

## Типы активации

Три режима активации определяются `BuffActivationType`:

### Burst

Одноразовая активация. `BurstActivation()` вызывается единожды; бафф немедленно переходит в `Disabled`. Используется для мгновенных эффектов вроде зелья лечения.

```csharp
// В HealthPotionBuff:
protected override void BurstActivation()
{
    _playerHealth.Heal(_healAmount);
    SpawnAndFadeEffectAsync().Forget();
}
```

VFX для burst-баффов спаунится и сразу получает `TriggerStop()` - система частиц плавно затухает, а `GameObject` уничтожается когда срабатывает observable `OnStopped`.

### Constant

Применяется один раз и остаётся активным навсегда. `ConstantActivation()` напрямую мутирует стат игрока (например, `_playerAttack.Damage *= _damageMultiplier`) и спаунит постоянный VFX. Изменение стата записывается в `PlayerStats` при сохранении, поэтому при восстановлении число уже корректное.

```csharp
// В DamageBuff:
protected override void ConstantActivation()
{
    _playerAttack.Damage *= _damageMultiplier;
    SpawnEffectAsync(BuffOwnerTransform, ...).Forget();
}

// Вызывается при восстановлении — стат уже применён, нужна только визуальная часть:
protected override void OnConstantRestored()
{
    SpawnEffectAsync(BuffOwnerTransform).Forget();
}
```

### Duration

Запускает корутин тик-цикл на `TotalDuration` секунд. Три виртуальных хука срабатывают в ходе цикла:

| Хук | Когда |
|---|---|
| `OnDurationStarted()` | Однажды, до первого тика — применить эффекты, заспаунить VFX |
| `OnDurationTick()` | Каждый кадр пока активен — per-frame эффекты (например, лечение в секунду) |
| `OnDurationEnded()` | Однажды, когда время вышло — откатить эффекты, запустить угасание VFX |

Тик-цикл работает через `ICoroutineRunner` (MonoBehaviour `GameInstance`), поэтому переживает переходы между сценами, не будучи привязан к объекту текущей сцены.

---

## Конкретные реализации баффов

### `HealthPotionBuff` *(Burst)*
Читает параметры `HealAmount` и `EffectLifetime` из `BuffStaticData`. Мгновенно лечит игрока на `HealAmount`. Спаунит VFX, вызывает `IParticleSmoothFade.TriggerStop()` и уничтожает эффект когда срабатывает `OnStopped` (или через `EffectLifetime` секунд если `IParticleSmoothFade` отсутствует на префабе).

### `DamageBuff` *(Constant)*
Читает `DamageMultiplier`. Умножает `PlayerAttack.Damage` в `ConstantActivation()`. При восстановлении только заново спаунит VFX, поскольку умноженный урон уже в `PlayerStats`.

### `HealthBuff` *(Constant)*
Читает `MaxHealthBonus`. Увеличивает максимальное здоровье игрока через `PlayerHealth`. Без VFX.

### `SpeedBuff` *(Duration)*
Читает `SpeedMultiplier` и `FadeOutThreshold`. Применяет `PlayerMove.ApplySpeedMultiplier()` в `OnDurationStarted()`, откатывает в `OnDurationEnded()`. В `OnDurationTick()` проверяет `elapsed >= TotalDuration * (1 - FadeOutThreshold)` и однократно вызывает `IParticleSmoothFade.TriggerStop()` при пересечении порога.

### `RegenBuff` *(Duration)*
Читает `HealPerSecond` и `FadeOutThreshold`. Вызывает `PlayerHealth.Heal(HealPerSecond * Time.UnscaledDeltaTime)` каждый тик. Использует ту же схему порога угасания, что и `SpeedBuff`.

### `RageBuff` *(Duration)*
Читает `IncomingDamageModifier`, `OutgoingDamageMultiplier` и `FadeOutThreshold`. Снижает входящий урон через `PlayerHealth.ApplyDamageModifier()` и умножает исходящий урон через `PlayerAttack.Damage`. Оба изменения откатываются в `OnDurationEnded()`.

---

## Визуальные эффекты

Вся загрузка VFX проходит через `BuffBase.SpawnEffectAsync()`:

```csharp
protected async UniTask SpawnEffectAsync(Transform parent = null, CancellationToken ct = default)
{
    if (_buffStaticData.BuffEffectPrefab == null || string.IsNullOrEmpty(...AssetGUID))
        return;

    DestroyEffect(); // защита от стакинга — уничтожить предыдущий перед спауном нового
    SpawnedEffect = await _assetLoader.InstantiateAsync(_buffStaticData.BuffEffectPrefab, parent);
}
```

Ссылка на префаб — это `AssetReference` в `BuffStaticData`, поэтому эффекты загружаются по требованию через Addressables и не присутствуют в памяти пока бафф не активирован. `DestroyEffect()` освобождает Addressables-хэндл и уничтожает `GameObject` за один вызов.

`IParticleSmoothFade` — кастомный интерфейс на VFX-префабах, предоставляющий `TriggerStop()` и `Observable<Unit> OnStopped`. Duration и burst-баффы используют его для плавного затухания системы частиц в нужный момент, а не жёсткого уничтожения.

---

## BuffTrackerService

`BuffTrackerService` — единственный владелец всех активных инстансов баффов во время игровой сессии.

### Реестр

Внутренне хранит `Dictionary<BuffClassName, List<BuffBase>>`. Класс баффа может иметь несколько инстансов (игрок теоретически мог бы применить один бафф дважды), поэтому каждый ключ маппится на список.

### Публичный API

```csharp
void AddBuff(BuffBase buff, BuffClassName className)
void RemoveBuff(BuffBase buff, BuffClassName className)
IReadOnlyList<BuffBase> GetPlayerBuffs(BuffClassName className)
void Cleanup()          // полный сброс — вызывается при загрузке уровня
void CleanupActiveBuffs() // вызывает Cleanup() на каждом живом инстансе
```

`Cleanup()` вызывается в начале `ReadProgress()` для выброса всех инстансов, указывающих на объект игрока предыдущей сцены — это предотвращает подбор устаревших записей при восстановлении баффов.

---

## Сохранение и восстановление

### Сохранение (`WriteToProgress`)

Вызывается `SaveLoadService` в рамках общего прохода сохранения. Итерирует `_playerBuffs` и записывает снапшот `BuffSaveEntry` для каждого активного баффа:

```csharp
playerProgress.BuffsRegistry.PlayerBuffs.Add(new BuffSaveEntry
{
    ClassName = className,
    ActivationType = buff.ActivationType,
    State = state,
    RemainingDuration = buff.RemainingDuration,
});
```

Баффы в состоянии `Disabled` (Burst-баффы, уже отработавшие) пропускаются — они не несут значимого состояния для восстановления.

### Восстановление (`ReadProgress`)

Вызывается после спауна GameObject игрока (чтобы `IPlayerReader.GetPlayer()` возвращал валидную ссылку). Берёт снапшот списка записей во избежание `InvalidOperationException`, если `WriteToProgress` будет вызван в середине итерации.

Для каждой записи:

| ActivationType | Действие при восстановлении |
|---|---|
| `Duration` | `buff.SetRemainingDuration(entry.RemainingDuration)` → `buff.Activate()` |
| `Constant` | `buff.RestoreConstantBuff()` (помечает Active, вызывает `OnConstantRestored()` для визуалов) |
| `Burst` | Пропускается (уже Disabled в любом валидном сейве) |
| `Passive` | Регистрируется в трекере, но не активируется — игрок ещё не использовал его |

Constant-баффы **не** перезаписывают статы при восстановлении. Числа уже запечены в `PlayerStats` из сейва; повторное применение удвоило бы модификатор.

---

## BuffFactory

`BuffFactory` (реализующая `IBuffFactory`) создаёт конкретные инстансы баффов по значению enum `BuffClassName`. Резолвит `BuffStaticData` из `StaticDataService`, затем вызывает `new КонкретныйТипБаффа(...)` со всеми необходимыми зависимостями из DI-контейнера.

Это единственное место, где живёт маппинг между `BuffClassName` и конкретным C#-классом. Добавление нового баффа требует его регистрации в `BuffFactory` — автодискавери на основе рефлексии не предусмотрено.

---

## Добавление нового баффа

1. **Создать конфиг ScriptableObject** — создать новый ассет `BuffStaticData`, задать уникальное значение enum `BuffClassName`, установить `ActivationType`, длительность и параметры (через список `BuffParameters` с именованными float-значениями).
2. **Добавить значение enum** в `BuffClassName` и `BuffActivationType` при необходимости.
3. **Создать C#-класс** — наследовать `BuffBase`, переопределить нужные хуки (`BurstActivation`, `ConstantActivation` или `OnDurationStarted` / `OnDurationTick` / `OnDurationEnded`).
4. **Зарегистрировать в `BuffFactory`** — добавить `case BuffClassName.YourBuff:`, конструирующий новый класс.
5. **Добавить иконку** в ассет `BuffStaticData` как `AssetReference<Sprite>`.
6. **Опционально создать VFX-префаб**, реализующий `IParticleSmoothFade`, и назначить его в `BuffEffectPrefab` конфига.

<!-- 📸 Скриншот: инспектор BuffStaticData со списком параметров и хотбар с иконками активных баффов -->
