[🇬🇧 English](Testing-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Testing-RU)

# Тестирование

## Содержание
- [Обзор](#обзор)
- [Тестовая инфраструктура — ZenjexTestBootstrap](#тестовая-инфраструктура--zenjextestbootstrap)
- [Edit Mode тесты](#edit-mode-тесты)
- [Play Mode тесты](#play-mode-тесты)
- [Перфоманс-тесты](#перфоманс-тесты)
- [Соглашения по тестированию](#соглашения-по-тестированию)

---

## Обзор

В проекте **53 тестовых файла**, разбитых по двум сборкам — `Code.Tests.EditMode` и `Code.Tests.PlayMode`. Тестовый набор покрывает целостность данных, логику сервисов, интеграцию MonoBehaviour и перфоманс-бенчмарки.

| Сборка | Фреймворк | Фокус покрытия |
|---|---|---|
| EditMode | NUnit + NSubstitute | Чистая C#-логика, модели данных, сервисы |
| PlayMode | NUnit + NSubstitute + Unity Test Framework | Жизненный цикл MonoBehaviour, физика, интеграционные цепочки |
| Performance | Unity Performance Testing Package | Тайминги горячих методов, стабильность кадра |

---

## Тестовая инфраструктура — ZenjexTestBootstrap

Все PlayMode-тесты, работающие с `ZenjexBehaviour`-компонентами, требуют наличия минимального DI-контейнера до первого вызова `Awake()`. `ZenjexTestBootstrap` — статический хелпер, чисто решающий эту задачу.

### Инициализация контейнера

```csharp
[UnitySetUp]
public IEnumerator SetUp()
{
    yield return ZenjexTestBootstrap.Initialize();
    // DI-контейнер активен — можно добавлять ZenjexBehaviour-компоненты
}
```

`Initialize()` создаёт `GameObject` с компонентом `TestRootInstaller` и уступает один кадр. Unity вызывает `Awake()` на `TestRootInstaller`, который строит контейнер и заполняет `ProjectRootInstaller.RootContainer`. Поскольку `TestRootInstaller` работает с `ExecutionOrder -280`, контейнер готов до любого `ZenjexBehaviour.Awake()` в тестовой сцене.

### Что регистрирует тестовый контейнер

```csharp
builder.RegisterValue(Substitute.For<ITimeService>(), ...);
builder.RegisterValue(Substitute.For<IInputService>(), ...);
builder.RegisterValue(Substitute.For<IPlayerDataSubervice>(), ...);
builder.RegisterValue(Substitute.For<IGameConfigSubservice>(), ...);
builder.RegisterValue(Substitute.For<IGameLog>(), ...);
builder.RegisterValue(Substitute.For<IAssetLoader>(), ...);
```

Все зарегистрированные зависимости — NSubstitute-моки. Если у компонента есть `[Zenjex]`-поле, не зарегистрированное здесь, `ZenjexInjector` логирует ошибку, но не бросает исключение — тесты не сламываются молчаливо.

### Teardown

```csharp
[TearDown]
public void TearDown()
{
    Object.Destroy(_testGameObject);
    ZenjexTestBootstrap.Cleanup();
}
```

`Cleanup()` использует рефлексию, чтобы обнулить статическое `ProjectRootInstaller.RootContainer` (у него приватный setter), затем уничтожает installer-`GameObject`. Это обязательно — без очистки статическое поле утечёт в следующий тестовый класс, вызывая ложные успехи или неожиданные падения.

### Хелпер CreatePlayerGameObject

`PlayerHealth` и `PlayerDeath` имеют атрибуты `[RequireComponent]`, автоматически добавляющие `PlayerAnimator` и `PlayerMove`. Без хелпера Unity добавит эти компоненты во время `AddComponent<PlayerDeath>()`, и они начнут тикать немедленно — до того как `ZenjexInjector` заполнит `ITimeService` и `IInputService`, вызывая каскадные `NullReferenceException`.

`CreatePlayerGameObject()` заранее добавляет `CharacterController`, стаб `Animator`, `PlayerAnimator` и `PlayerMove` в правильном порядке, затем **отключает** последние два, чтобы их `Update()`-циклы не работали во время тестов. Тест затем добавляет тестируемый компонент поверх этой стабильной основы.

---

## Edit Mode тесты

### SaveData

Тесты проверяют весь граф объекта `GameProgress` — каждая доменная секция тестируется независимо, а затем в композиции.

**`GameProgressTests`** — валидирует, что свежесконструированный `GameProgress` проходит `IsValid()`, что все доменные секции не-null, и что пустой/дефолтно-сконструированный прогресс проваливает валидацию.

**`PLayerStateTests`** и **`PlayerStatsTests`** — проверяют, что значения статов совпадают с данными мок-`IPlayerDataSubervice` и что `IsValid()` возвращает false когда любое критическое значение равно нулю.

**`BuffsRegistryTests`** и **`BuffSaveEntryTests`** — проверяют сериализацию снапшотов баффов, включая `RemainingDuration` и `BuffState`, плюс edge-case-файлы для null-реестров и списков с нулевым количеством.

**`EnemiesKilledTests`** — проверяет корректную инициализацию `HashSetData<string>` и добавление/запрос ID спаунеров.

**`SoulsCollectedTests`** — проверяет отслеживание количества и что `LeftSpawners` `DictionaryData` инициализируется пустым.

**`WorldDataTests`** и **`TransformOnLevelTests`** — проверяют целостность данных позиции/ротации и логику защиты `IsValid()` для `_initialSave`.

### Инвентарь

**`InventorySaveDataTests`** — проверяет количество слотов после `InitializeSlots`, что все слоты дефолтно пусты, и что повторный вызов `InitializeSlots` чисто перезаписывает предыдущий.

**`InventorySlotDataTests`** — проверяет дефолты конструктора, логику `IsEmpty`, поведение `Set()` и `Clear()`.

**`InventoryServiceTests`** — интеграционные тесты `InventoryService`: добавление предметов, удаление, выбор слота и edge cases (добавление в полный инвентарь, стакинг идентичных предметов).

### Кастомные коллекции

**`DictionaryDataTests`** — round-trip сериализации (добавить записи → `OnBeforeSerialize` → `OnAfterDeserialize` → проверить словарь), обработка null-ключей, отклонение дублирующих ключей, поведение `ForceSerialization()`.

**`HashSetDataTests`** — та же схема для `HashSetData<T>`.

**`PairDataTests`** — проверяет равенство и сериализацию структуры `PairData<TKey, TValue>`.

### Кастомные типы

**`Vector3DataTests`**, **`QuatDataTests`**, **`TransformDataTests`** — проверяют JSON round-trip, конвертацию в/из Unity-типов и edge cases (нулевые векторы, единичный кватернион).

**`TransformOnLevelTests`**, **`WorldDataTests`** — тесты защиты `IsValid()` для типов данных сохранений.

### FastMath

**`FMathTests`** — покрывает `FastSqrt`, `FastInvSqrt` (включая точный режим с двойной итерацией), `Clamp`, `FastNormalize`, `FastLength`, `FastDistance` и `DistanceSquared`. Все float-сравнения используют допуск `0.01f`. Один тест специально проверяет, что точный режим (`prescise: true`) точнее результата дефолтной одиночной итерации.

**`FastMathExtensionsTests`** — покрывает методы расширения для `Vector3` и `float3`.

### DevConsole

**`ConsoleStateTests`** — проверяет управление списком сообщений, применение фильтра и поведение `Clear()`.

**`CommandHistoryTests`** — проверяет навигацию вверх/вниз по истории, поведение на границах (wrap-around) и защиту от пустой истории.

**`DevConsoleServiceTests`** — интеграционный тест, проверяющий, что `Execute()` диспатчит в правильный `IConsoleCommand` и что неизвестные команды производят сообщение об ошибке.

Per-command тесты (`ClearCommandTests`, `FilterLogsCommandTests`, `HelpCommandTests`, `LogStatsCommandTests`, `SetFPSCommandTests`, `ToggleUnityLogsCommandTests`) проверяют валидацию аргументов, содержимое выходных сообщений и побочные эффекты на мок-зависимостях.

### Сервисы

**`BuffTrackerServiceTests`** — проверяет `AddBuff`, `RemoveBuff`, `GetPlayerBuffs`, `WriteToProgress` (корректность снапшота, Disabled-баффы исключаются), `ReadProgress` (маршрутизация восстановления по `ActivationType`) и `Cleanup`.

**`DragDropServiceTests`** — проверяет регистрацию источника/цели перетаскивания, логику переноса и отклонение невалидного переноса.

**`LootTrackerServiceTests`** — проверяет реактивные обновления счётчика лута и round-trip `WriteToProgress` / `ReadProgress`.

**`PersistentProgressServiceTests`** — проверяет, что `Progress` и `SystemSettings` корректно хранятся и извлекаются, и что `ProgressKey` и `SystemSettingsKey` различаются.

### Расширения

**`ArrayExtensionsTests`** и **`FunctionalExtensionsTests`** — проверяют цепочки `With<T>`, условный `With` и `Empty<T>` на массивах ссылочных типов.

---

## Play Mode тесты

### Smoke

**`MonoBehaviourSmokeTests`** — проверяет, что каждый критический `MonoBehaviour`-компонент может быть добавлен на `GameObject` без броска исключения: `PlayerHealth`, `PlayerDeath`, `EnemyHealth`, `EnemyDeath`, `SaveComponent`, `TriggerObserver`, `UniqueId`, `AsyncStartMonoBehaviour`. Составной тест добавляет все компоненты на один `GameObject` в одном блоке `Assert.DoesNotThrow`.

Тест `AsyncStartMonoBehaviour` специально проверяет, что `IsInitialized` по умолчанию `false` — компонент не должен самоинициализироваться.

### Интеграция — Враги

**`AggroTests`** — строит реальный компонент `Aggro` с зоной `TriggerObserver`-коллайдера и мок-`IMovableAgent`. Тесты: агент останавливается после `ManualStart()`; игрок входит в триггер → вызывается `ContinueFollowing()`; игрок покидает триггер → `StopFollowingImmediately()` НЕ вызывается немедленно (соблюдается `followDelay`); после ожидания дольше `followDelay` вызывается `StopFollowingImmediately()`; `Deactivate()` / `Activate()` переключают `enabled`; уничтожение объекта не бросает исключений.

**`EnemyHealthTests`** — проверяет, что `TakeDamage` уменьшает `CurrentHealth` с зажимом на нуле; `Heal` увеличивает с зажимом на `MaxHealth`; observable `IsDead` срабатывает когда здоровье достигает нуля.

**`EnemyDeathIntegrationTests`** — конструирует `EnemyHealth` и `EnemyDeath` на одном `GameObject`. Проверяет полный жизненный цикл: полное здоровье при старте, анимация смерти при нулевом здоровье, соблюдение `DisappearDelay` перед уничтожением `GameObject`.

### Интеграция — Игрок

**`PlayerHealthTests`** — зеркалит `EnemyHealthTests` для стороны игрока, включая сохранение/восстановление через `ReadProgress` / `WriteToProgress`.

**`PlayerDeathTests`** — проверяет цепочку смерти: здоровье достигает нуля → анимация смерти → `GameStateMachine.EnterState<MainMenuState>()` вызывается после задержки смерти.

### Инфраструктура

**`SaveComponentTests`** — проверяет, что `SaveComponent` вызывает `ISaveLoadService.SaveProgress()` при триггере метода `Save()`.

**`TriggerObserverTests`** — проверяет, что observables `OnTriggerEntered` и `OnTriggerExited` корректно срабатывают при входе/выходе коллайдера.

**`AsyncStartMonoBehaviourTests`** — проверяет, что `IsInitialized` переходит в `true` после завершения `StartAsync()`.

---

## Перфоманс-тесты

Перфоманс-тесты используют **Unity Performance Testing Package** (`Measure.Method` и `Measure.Frames`).

### `PlayerHealth_TakeDamage_PerformanceUnder1ms`

```
Warmup count:      5 запусков
Measurement count: 20 измерений
Iterations per measurement: 1 (каждая итерация вызывает TakeDamage 100×)
```

Базовая линия: здоровье игрока установлено в 1 000 000; каждый вызов вычитает 0.001, поэтому игрок не умирает в ходе измерения — это изолирует чистую стоимость метода от коллбэков цепочки смерти.

### `EnemyHealth_TakeDamage_PerformanceUnder1ms`

Та же структура что и у теста игрока, применённая к `EnemyHealth` с `MaxHealth = 1 000 000`.

### `GameObject_CreateAndDestroy_WithComponents_Under5ms`

```
Warmup count:      3
Measurement count: 10
```

Создаёт `GameObject` игрока со всеми необходимыми компонентами (через `CreatePlayerGameObject()`), затем вызывает `DestroyImmediate`. Измеряет накладные расходы полного пайплайна регистрации компонентов и инъекции при инстанцировании.

### `FrameTime_WithActivePlayerHealth_IsStable`

```
Warmup count:      5 кадров
Measurement count: 20 кадров
```

Использует `Measure.Frames()` для сэмплирования времени кадра с тикающим `PlayerHealth`-компонентом. Проверяется, что дисперсия frametime остаётся в пределах дефолтных допусков Unity Performance Testing Package.

---

## Соглашения по тестированию

- **Arrange–Act–Assert** — все тестовые методы следуют этой схеме без комментариев; структура очевидна из пустых строк.
- **Изоляция фикстур** — каждый тестовый класс создаёт свежие объекты в `[SetUp]` / `[UnitySetUp]` и уничтожает их в `[TearDown]` / `[UnityTearDown]`. Между тестами нет общего состояния.
- **Стратегия моков** — NSubstitute используется для всех интерфейсных моков. Конкретные зависимости, дешёвые в создании (ScriptableObjects, чистые C#-классы данных), инстанцируются напрямую, а не мокируются.
- **Допуск** — float-сравнения используют `Is.EqualTo(x).Within(tolerance)`. FastMath-тесты используют `0.01f`; перфоманс-тесты полагаются на встроенную агрегацию сэмплов Package.
- **Контракт `ZenjexTestBootstrap`** — каждый PlayMode-тест, работающий с `ZenjexBehaviour`, обязан вызвать `Initialize()` в setup и `Cleanup()` в teardown. Невызов `Cleanup()` вызывает утечку статического состояния.

<!-- 📸 Скриншот: Unity Test Runner с зелёными результатами всех тестов -->
