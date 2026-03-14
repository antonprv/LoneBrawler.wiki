[🇬🇧 English](Save-System-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Save-System-RU)

# Система сохранений

## Содержание
- [Обзор](#обзор)
- [GameProgress — модель данных](#gameprogress--модель-данных)
- [SaveLoadService](#saveloadservice)
- [IProgressReader / IProgressWriter](#iprogressreader--iprogresswriter)
- [Live Progress Sync](#live-progress-sync)
- [Сериализуемые коллекции](#сериализуемые-коллекции)
- [Кастомные векторные типы](#кастомные-векторные-типы)

---

## Обзор

Система сохранений построена вокруг единственного сериализуемого корневого объекта (`GameProgress`), агрегирующего всё изменяемое рантаймовое состояние. Сериализация выполняется через Newtonsoft Json.NET. Хранилище — `PlayerPrefs` для локальных сохранений и Yandex cloud API для облачных (когда включены). Каждый компонент, владеющий персистентным состоянием, реализует `IProgressReader` и/или `IProgressWriter` — сервис сохранения собирает всех writers, зарегистрированных в `GameFactory.ProgressWriters`, и вызывает их за один проход.

---

## GameProgress — модель данных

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

### Доменные секции

**`WorldData`** — хранит `TransformOnLevel` (последняя позиция, ротация и имя сцены игрока), `LastTeleportUniqueName` и `LastTeleportTimeUTC`. `IsValid()` возвращает `false` если `TransformOnLevel` ни разу не записывался (начальное состояние сейва), предотвращая спаун по телепорту до того как игрок хоть раз переместился.

**`PLayerState`** — `MaxHealth` и `CurrentHealth`. Инициализируется из `IPlayerDataSubervice` при новой игре. `IsValid()` возвращает `false` если оба значения нулевые (дефолтный конструктор, никогда не заполнялся).

**`PlayerStats`** — `MovementSpeed`, `RotationSpeed`, `Damage`, `Range`, `Radius`, `MaxEnemiesHit`. Это *модифицированные* значения — если у игрока есть активные Constant-баффы, умноженные значения хранятся здесь, а не базовые. Это намеренно: восстановление Constant-баффа не должно повторно применять множитель.

**`EnemiesKilled`** — содержит `HashSetData<string> ClearedSpawners`. Когда все враги из спаунера убиты, уникальный ID спаунера добавляется сюда. При следующей загрузке спаунер читает `ReadProgress` и пропускает спаун если его ID уже в сете.

**`SoulsCollected`** — `Amount` (текущий баланс) и `DictionaryData<string, Vector3> LeftSpawners` (ID спаунеров к позициям для душ, которые были дропнуты, но ещё не собраны).

**`BuffsRegistry`** — `List<BuffSaveEntry>`, где каждая запись хранит `ClassName`, `ActivationType`, `State` и `RemainingDuration`. Детали восстановления см. в [Системе баффов](Buff-System-RU).

**`InventorySaveData`** — два `List<InventorySlotData>` (основной инвентарь + хотбар) и `SelectedHotbarIndex`. Каждый `InventorySlotData` хранит `BuffClassName` и `Count`.

### Защитные проверки

Каждая секция реализует `IsValid()`. `GameProgress` сам предоставляет составные проверки:

```csharp
public bool IsWorldDataValid()   => PlayerWorldData != null && PlayerWorldData.IsValid();
public bool IsPlayerStatsValid() => PlayerStats != null && PlayerStats.IsValid();
public bool IsPlayerDataValid()  => PLayerState != null && PLayerState.IsValid();
```

`LoadProgressState` использует их для решения: загружать сейв или создать свежий `GameProgress`.

---

## SaveLoadService

`SaveLoadService` — центральный координатор сохранения и загрузки. Получает все необходимые сервисы через конструкторную инъекцию.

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

Флаг `isInitial` устанавливается в `true` только при старте новой игры. В этом случае проход writers полностью пропускается — запись геймплейного состояния *предыдущей* сессии в свежий `GameProgress` испортила бы новую игру.

Настройки звука (`SystemSettings`) всегда сохраняются независимо от `isInitial`, потому что настройки громкости не зависят от сессии.

### `LoadProgress()` и `LoadSettings()`

Оба метода десериализуют из `PlayerPrefs` и возвращают `null` при отсутствии ключа. Вызывающий код (`LoadProgressState`) обязан проверять null и конструировать дефолтный `GameProgress` при необходимости.

---

## IProgressReader / IProgressWriter

Эти интерфейсы отделяют систему сохранений от отдельных геймплейных компонентов.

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

Любой компонент, которому нужно персистить состояние, реализует один или оба. `GameFactory` регистрирует каждый созданный компонент, реализующий эти интерфейсы, в списках `ProgressReaders` и `ProgressWriters`.

### Флоу при загрузке уровня

```
LoadLevelState
    │
    ├── GameFactory.CreatePlayer() → регистрирует PlayerHealth, PlayerMove в ProgressReaders/Writers
    ├── GameFactory.CreateEnemySpawners() → регистрирует инстансы EnemyLootSpawner
    ├── GameFactory.CreateLevelTeleports() → без участия прогресса
    │
    └── InformProgressReaders(GameProgress)
            │  вызывает ReadProgress() на каждом зарегистрированном IProgressReader
            ▼
        PlayerHealth восстанавливает CurrentHealth / MaxHealth
        PlayerMove восстанавливает MovementSpeed / RotationSpeed
        EnemyLootSpawner проверяет ClearedSpawners → пропускает или спаунит
        SoulsTrackerService восстанавливает количество душ
```

### Флоу при сохранении

```
SaveLoadService.SaveProgress()
    │
    └── foreach writer in GameFactory.ProgressWriters:
            writer.WriteToProgress(progress)
            │
        PlayerHealth записывает CurrentHealth / MaxHealth → PLayerState
        PlayerMove записывает MovementSpeed → PlayerStats
        PlayerHealth записывает трансформ → WorldData (через SaveComponent)
```

---

## Live Progress Sync

`LiveProgressSync` — `ZenjexBehaviour`, управляющий автоматическими сохранениями во время геймплея.

### Цикл автосохранения

```csharp
private IEnumerator SyncLoop()
{
    var interval = new WaitForSeconds(SyncIntervalSeconds); // 5 секунд
    while (true)
    {
        yield return interval;
        _saveLoad.SaveProgress();
    }
}
```

Цикл запускается в `GameLoopState.Enter()` и останавливается в `GameLoopState.Exit()`. В сцене главного меню не работает — `StartSyncLoop()` проверяет имя активной сцены и возвращает управление досрочно если это меню.

### Сохранение при выгрузке страницы

```csharp
public void OnQuitGame()
{
    _saveLoad?.SaveProgress();
}
```

`OnQuitGame` вызывается Yandex Games SDK (плагин YG) когда вкладка браузера закрывается или обновляется. Метод должен быть публичным без параметров — SDK вызывает его по имени через JavaScript interop. Сохранение синхронное для гарантии завершения до выгрузки страницы.

---

## Сериализуемые коллекции

Встроенная сериализация Unity не поддерживает `Dictionary<K,V>` и `HashSet<T>`. Проект предоставляет кастомные сериализуемые замены.

### DictionaryData\<TKey, TValue\>

Расширяет `Dictionary<K,V>` и реализует `ISerializationCallbackReceiver`:

```csharp
[SerializeField] private List<TKey>   keyData   = new();
[SerializeField] private List<TValue> valueData = new();

public void OnBeforeSerialize()  => SynchronizeListsWithDictionary();
public void OnAfterDeserialize() => RebuildDictionaryFromSerializedData();
```

`RebuildDictionaryFromSerializedData` использует `Mathf.Min(keyData.Count, valueData.Count)` для защиты от несовпадения длин списков (может возникнуть после Undo в Editor) и пропускает null или дефолтные ключи. `ForceSerialization()` предоставлен для редакторного кода, который вручную модифицирует словарь и требует немедленной синхронизации списков.

### HashSetData\<T\>

Следует той же схеме `ISerializationCallbackReceiver`. Backing `List<T>` дедуплицируется при `OnAfterDeserialize` для поддержания семантики сета, даже если сериализованные данные содержат дубликаты.

Оба типа имеют реализации `PropertyDrawer`, поэтому в инспекторе отображаются как стандартные Unity list-поля, а не как несериализованные объекты.

---

## Кастомные векторные типы

`Vector3`, `Quaternion` и `Transform` от Unity не JSON-сериализуемы по умолчанию. Проект определяет сериализуемые аналоги:

| Кастомный тип | Unity-аналог | Примечания |
|---|---|---|
| `Vector3Data` | `Vector3` | Поля `x`, `y`, `z`; расширения `ToVector3()` / `FromVector3()` |
| `QuatData` | `Quaternion` | `x`, `y`, `z`, `w`; `QuatComplex` для slerp-математики |
| `TransformData` | позиция + ротация + масштаб | Используется в `PlayerWorldData` |
| `Coordinates` | позиция + ротация (без масштаба) | Используется в позициях спаунеров `LevelStaticData` |

Все четыре имеют реализации `PropertyDrawer`, отображающие их идентично нативным виджетам Unity в инспекторе. Расширения конвертации (`UnityConversionExtensions`) предоставляют `ToTransformData()`, `ToCoordinates()` и т.д.

<!-- 📸 Скриншот: данные сохранения PlayerPrefs в dev tools браузера, демонстрирующие JSON-структуру -->
