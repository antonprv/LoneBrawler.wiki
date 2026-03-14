[🇬🇧 English](Zenjex-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Zenjex-RU)

# Zenjex — DI Framework

> GitHub: [antonprv/Zenjex](https://github.com/antonprv/Zenjex) · Документация: [antonprv.github.io/zenjex-website](https://antonprv.github.io/zenjex-website/docs.html)

## Содержание
- [Что такое Zenjex](#что-такое-zenjex)
- [Ключевые концепции](#ключевые-концепции)
- [Проходы инъекции](#проходы-инъекции)
- [ZenjexBehaviour](#zenjexbehaviour)
- [Binding API](#binding-api)
- [Scene-scoped контейнеры](#scene-scoped-контейнеры)
- [IInitializable](#iinitializable)
- [Рантаймовое инстанцирование](#рантаймовое-инстанцирование)
- [Редакторный дебаггер](#редакторный-дебаггер)
- [Справочник по порядкам выполнения](#справочник-по-порядкам-выполнения)

---

## Что такое Zenjex

Zenjex - собственный DI-фреймворк, написанный с нуля для этого проекта и впоследствии выпущенный как open-source. Предоставляет **Zenject-совместимый API** поверх контейнера **Reflex**, добавляя Unity-специфичную механику инъекции, которую Reflex не предоставляет нативно:

- Инъекция полей / свойств / методов по атрибуту `[Zenjex]`
- Три прохода автоматической инъекции по сцене с дедупликацией
- Базовый класс `ZenjexBehaviour` с гарантией инъекции до `Awake`
- Хук жизненного цикла `IInitializable`
- `ZenjexSceneContext` для scene-scoped sub-контейнеров
- Встроенный редакторный дебаггер

Фреймворк поставляется как отдельный Unity-пакет и переиспользуется в разных проектах.

---

## Ключевые концепции

### Атрибут `[Zenjex]`

Пометьте любое приватное readonly-поле, свойство или метод атрибутом `[Zenjex]` для запроса инъекции:

```csharp
public class PlayerMove : ZenjexBehaviour
{
    [Zenjex] private readonly IInputService _input;
    [Zenjex] private readonly ITimeService _time;
    [Zenjex] private readonly IPlayerDataSubervice _playerData;

    protected override void OnAwake()
    {
        // _input, _time, _playerData уже заполнены
    }
}
```

`ZenjexInjector` кеширует результат рефлексии по типу в `Dictionary<Type, TypeZenjexInfo>`, поэтому сканирование `GetFields` / `GetProperties` / `GetMethods` выполняется ровно один раз на тип за время жизни приложения.

### RootContext

`RootContext` - статический фасад над `ProjectRootInstaller.RootContainer`. Предоставляет три члена:

```csharp
RootContext.Runtime      // живой Container — для постинициализационных биндингов
RootContext.HasInstance  // проверка перед резолвом
RootContext.Resolve<T>() // типизированный резолв
RootContext.Resolve(Type) // нетипизированный резолв (внутри ZenjexInjector)
```

---

## Проходы инъекции

`ZenjexRunner` подписывается на три события при `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]` и управляет всей инъекцией на уровне сцен автоматически.

### Проход 1 — `OnContainerReady`

Срабатывает **синхронно внутри `ProjectRootInstaller.Awake()`** с `ExecutionOrder -280`. К моменту когда любой другой `Awake()` в сцене запустится (порядок выполнения > -280), `ZenjexRunner.OnContainerReady` уже обошёл все корневые `GameObject`-ы во всех загруженных сценах и инжектировал все `[Zenjex]`-поля.

Это наиболее распространённый и чистый путь инъекции.

### Проход 2 — `OnGameLaunched`

Срабатывает **после завершения `InstallGameInstanceRoutine()`** и вызова `LaunchGame()`. Используется для объектов, зависящих от биндингов, добавленных в ходе асинхронной настройки - например, сервисов, регистрируемых только после загрузки Addressables.

### Проход 3 — `SceneManager.sceneLoaded`

Срабатывает для **аддитивно загруженных сцен после запуска**. Поскольку Unity к этому моменту уже вызвал `Awake()` на `MonoBehaviour`-компонентах новой сцены, инъекция происходит *после* `Awake()`. `ZenjexRunner` выдаёт предупреждение `ZNX-LATE` в консоли для каждого такого компонента, направляя разработчика использовать `ZenjexBehaviour` для гарантированного тайминга.

### Дедупликация

Каждый инжектированный инстанс записывается по `GetInstanceID()` в `HashSet<int>`. Перед инъекцией `ZenjexRunner` проверяет этот сет - если ID присутствует, объект пропускается. `ZenjexBehaviour.Awake()` вызывает `ZenjexRunner.MarkInjected(this)`, предрегистрируя себя, так что ни один проход его больше не обрабатывает.

```
Проход 1 инжектирует:  Компонент A (plain MonoBehaviour)
ZenjexBehaviour.Awake инжектирует: Компонент B → MarkInjected(B)
Проход 2 инжектирует:  Компонент C (зависит от позднего биндинга)
                       Компонент B → пропущен (уже в HashSet)
Проход 3 инжектирует:  Компонент D (аддитивная сцена) → предупреждение ZNX-LATE
```

---

## ZenjexBehaviour

`ZenjexBehaviour` - рекомендуемый базовый класс для любого `MonoBehaviour`, использующего `[Zenjex]`-инъекцию. Запускается с `ExecutionOrder -100` (позже `ProjectRootInstaller` с -280, но раньше дефолтного 0), поэтому контейнер всегда готов.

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

**Переопределяйте `OnAwake()` вместо `Awake()`** - к моменту запуска `OnAwake()` каждое `[Zenjex]`-поле гарантированно не-null.

Для plain `MonoBehaviour`-классов (не наследующих `ZenjexBehaviour`) Проход 1 покрывает инъекцию если компонент присутствует в сцене при старте. Для динамически инстанциированных plain `MonoBehaviour` вызовите `ZenjexRunner.InjectGameObject(go)` вручную.

---

## Binding API

Биндинги регистрируются в `ProjectRootInstaller.InstallBindings(ContainerBuilder builder)` через fluent `BindingBuilder<T>`.

### Базовый биндинг типа

```csharp
// Интерфейс → конкретный тип, lazy синглтон
builder.Bind<ISaveLoadService>()
       .To<SaveLoadService>()
       .AsSingle();

// Eager синглтон (создаётся сразу при сборке контейнера)
builder.Bind<IGameStateMachine>()
       .To<GameStateMachine>()
       .BindInterfacesAndSelf()
       .AsEagerSingleton();
```

### Биндинг инстанса

```csharp
var config = Resources.Load<GameConfig>("GameConfig");
builder.Bind<GameConfig>()
       .FromInstance(config)
       .AsSingle();
```

### Prefab-based MonoBehaviour синглтон

```csharp
builder.Bind<CameraFollow>()
       .BindInterfacesAndSelf()
       .FromComponentInNewPrefab(cameraFollowPrefab)
       .WithGameObjectName("Camera")
       .UnderTransformGroup("Infrastructure")
       .NonLazy();
```

`UnderTransformGroup` создаёт именованный родительский `GameObject` и парентит инстанциированный префаб под него, поддерживая порядок в иерархии сцены.

### Конструктор со смешанными аргументами

Некоторым сервисам нужны и контейнерные зависимости, и явные значения (например, ссылка на заспауненный префаб). `WithArguments` передаёт явные значения; остальные параметры конструктора резолвятся из контейнера:

```csharp
builder.Bind<InputService>()
       .BindInterfacesAndSelf()
       .WithArguments(playerInput, cinemachineProvider)
       .AsSingle();
```

### Scoped биндинги

`CopyIntoDirectSubContainers()` помечает биндинг как scoped - каждый sub-контейнер сцены (создаваемый `SceneInstaller`) получает собственный инстанс:

```csharp
builder.Bind<LevelProgressWatcher>()
       .BindInterfacesAndSelf()
       .CopyIntoDirectSubContainers()
       .AsSingle(); // scoped синглтон на sub-контейнер
```

### Справочник по лайфтаймам

| Метод | Лайфтайм | Resolution |
|---|---|---|
| `AsSingle()` / `AsSingleton()` | Singleton | Lazy |
| `NonLazy()` / `AsEagerSingleton()` | Singleton | Eager |
| `AsTransient()` | Transient | Lazy (новый инстанс на каждый резолв) |
| `CopyIntoDirectSubContainers().AsSingle()` | Scoped | Lazy на sub-контейнер |

### Постинициализационный рантаймовый биндинг

После сборки контейнера `RootContext.Runtime` даёт прямой доступ для регистрации значений, обнаруженных в рантайме:

```csharp
// Внутри InstallGameInstanceRoutine, после загрузки Addressables:
RootContext.Runtime.RegisterValue(loadedConfig, new[] { typeof(ILevelConfig) });
```

---

## Scene-scoped контейнеры

`ZenjexSceneContext` ведёт словарь `Container`-инстансов, ключом которого является `Scene.handle`. `SceneInstaller` — `MonoBehaviour` в каждой геймплейной сцене — строит sub-контейнер, наследующий от корневого, и регистрирует его:

```csharp
// Из любого глобального сервиса или состояния машины состояний:
var sceneContainer = ZenjexSceneContext.GetActive();
var watcher = sceneContainer.Resolve<LevelProgressWatcher>();

// Или напрямую:
ZenjexSceneContext.Resolve<LevelProgressWatcher>();
```

При выгрузке сцены `SceneInstaller.OnDestroy()` вызывает `ZenjexSceneContext.Unregister(scene)`, диспозя sub-контейнер и освобождая все scoped-инстансы.

---

## IInitializable

Сервисы, которым нужно выполнить код после инъекции, но до `LaunchGame()`, реализуют `IInitializable`:

```csharp
public class GameStateMachine : IInitializable
{
    private readonly StateFactory _stateFactory;

    public GameStateMachine(StateFactory stateFactory) =>
        _stateFactory = stateFactory;

    public void Initialize() => EnterState<BootstrapperState>();
}
```

Чтобы сервис был обнаружен, он **должен предоставлять `IInitializable` как контракт**:

```csharp
builder.Bind<GameStateMachine>()
       .BindInterfacesAndSelf() // регистрирует IInitializable, IGameStateMachine, GameStateMachine
       .AsEagerSingleton();
```

`ProjectRootInstaller` вызывает `container.All<IInitializable>()` и итерирует, вызывая `Initialize()` на каждом. Порядок выполнения внутри группы определяется порядком регистрации.

---

## Рантаймовое инстанцирование

Для `GameObject`-ов, создаваемых после запуска через `Instantiate()`, вызывайте `ZenjexRunner.InjectGameObject(go)` сразу после инстанцирования:

```csharp
var enemy = Object.Instantiate(enemyPrefab);
ZenjexRunner.InjectGameObject(enemy);
```

Это обходит все `MonoBehaviour`-компоненты в иерархии (включая неактивные) и инжектирует те, что имеют `[Zenjex]`-поля. Компоненты, уже имеющие запись в сете `_injected`, пропускаются. `GameFactory` - центральная фабрика объектов - вызывает это внутренне после каждого `InstantiateAsync`, поэтому отдельным системам делать это вручную не нужно.

---

## Редакторный дебаггер

Откройте через **Window → Analysis → Reflex Debugger**.

Окно имеет две вкладки:

**Вкладка Reflex** - показывает дерево всех биндингов в корневом контейнере, фильтруемое по имени типа. Полезно для проверки, что сервис зарегистрирован под нужным интерфейсом.

**Вкладка Zenjex** - показывает таблицу каждого инжектированного объекта с колонками: имя типа, имя `GameObject`, сцена, проход инъекции и флаг поздней инъекции. Поле поиска фильтрует список типов слева и записи инъекций справа. Записи `ZNX-LATE` подсвечиваются, упрощая поиск компонентов для конвертации в `ZenjexBehaviour`.

<!-- 📸 Скриншот: окно Reflex Debugger открытое на вкладке Zenjex с записями инъекций -->
