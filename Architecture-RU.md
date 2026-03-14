[🇬🇧 English](Architecture-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Architecture-RU)

# Архитектура

## Содержание
- [Обзор](#обзор)
- [Game State Machine](#game-state-machine)
- [Dependency Injection — Zenjex](#dependency-injection--zenjex)
- [Addressables и управление ассетами](#addressables-и-управление-ассетами)
- [InstallerFactory и последовательность запуска](#installerfactory-и-последовательность-запуска)

---

## Обзор

Проект построен на трёх архитектурных опорах: **Game State Machine**, управляющая жизненным циклом приложения; **кастомный DI-фреймворк Zenjex**, связывающий все сервисы; и **Unity Addressables** с кеширующим слоем для загрузки ассетов по требованию. Вместе они определяют последовательность запуска, владение всеми рантаймовыми объектами и контракты между системами.

---

## Game State Machine

### Назначение

`GameStateMachine` - единственная точка входа для всех крупных переходов состояния приложения. В каждый момент времени активно ровно одно состояние. Только через машину инициируются загрузки сцен, рестарт игры и переходы в меню.

### Типы состояний

Два интерфейса определяют контракт для всех состояний:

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

`IGameExitableState` добавляет `Exit()` и `StateType Type { get; }`, поэтому машина всегда может выйти из текущего состояния перед входом в следующее - вне зависимости от конкретного класса.

### Граф переходов

```
BootstrapperState
    │  загружает Addressables, строит DI-контейнер, инициализирует сервисы
    ▼
LoadProgressState
    │  читает PlayerPrefs / облачный сейв, валидирует GameProgress
    ▼
MainMenuState
    │  создаёт UI главного меню, ждёт ввода игрока
    ▼
LoadLevelState  ← получает string payload (ключ уровня)
    │  сохраняет прогресс, загружает сцену, спаунит игрока
    ▼
GameLoopState
    │  запускает LiveProgressSync, активирует геймплей
```

### Реализация машины

Сама машина не содержит геймплейной логики. Она вызывает `Exit()` на уходящем состоянии, резолвит новое через `StateFactory` и вызывает `Enter()` / `Enter(payload)`:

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

`StateFactory` резолвит состояния из DI-контейнера, поэтому каждое состояние получает зависимости через конструкторную инъекцию - никаких service locator-вызовов внутри логики состояний.

### Запрос текущего состояния

`GetCurrentState()` возвращает значение enum `StateType`, позволяя любой системе проверить текущую фазу приложения без прямой ссылки на внутренности машины.

<!-- 📸 Скриншот: диаграмма переходов или инспектор GameInstance с активным состоянием -->

---

## Dependency Injection — Zenjex

Zenjex подробно разобран в отдельной статье: **[Zenjex — DI Framework](Zenjex-RU)**.

Кратко для контекста архитектуры: все сервисы, зарегистрированные в `ProjectRootInstaller.InstallBindings()`, доступны глобально через `RootContext`. Компоненты `ZenjexBehaviour` получают зависимости автоматически до вызова `OnAwake()`. Двухфазный бутстрап (`OnContainerReady` → `OnGameLaunched`) гарантирует, что даже асинхронно загруженные объекты будут инжектированы до первого использования.

---

## Addressables и управление ассетами

### AssetLoader

`AssetLoader` - единственный шлюз для всех рантаймовых операций с ассетами. Оборачивает Unity Addressables двумя слоями состояния:

- **`_completedHandles`** - кеширует `AsyncOperationHandle` по GUID/адресу после первой успешной загрузки. Последующие вызовы `LoadAsync<T>` с тем же ключом сразу возвращают кешированный результат, минуя Addressables.
- **`_calledHandles`** - отслеживает каждый когда-либо запрошенный хэндл. Используется в `Cleanup()` для единовременного освобождения всех хэндлов.
- **`_instantiatedObjects`** - отслеживает хэндлы из `InstantiateAsync`. `Cleanup()` вызывает `Addressables.ReleaseInstance()` на каждом - уничтожает GameObject и освобождает ссылку на бандл.

### API

```csharp
UniTask<T>         LoadAsync<T>(AssetReference assetReference)
UniTask<T>         LoadAsync<T>(string assetAddress)
UniTask<GameObject> InstantiateAsync(string address)
UniTask<GameObject> InstantiateAsync(string address, Transform parent)
UniTask<GameObject> InstantiateAsync(AssetReference assetReference)
UniTask<GameObject> InstantiateAsync(AssetReference assetReference, Transform parent)
T                  Load<T>(string path)   // синхронный fallback через Resources
void               Cleanup()
```

### Предзагрузка

`AssetsPreloader` запускается при старте (внутри `LoadProgressState`) и прогревает заданный список Addressable-адресов до начала геймплея. Это предотвращает задержки при первом обращении к часто используемым ассетам - префабам врагов, VFX и т.д.

### Константы адресов

Все Addressable-ключи определены строковыми константами в статических классах `AssetAddresses` (по одному на каждый фиче-домен). Это исключает строковые литералы по всей кодовой базе и превращает опечатки в адресах в ошибки при рефакторинге.

<!-- 📸 Скриншот: окно Addressables Groups с организацией ассетов -->

---

## InstallerFactory и последовательность запуска

`InstallerFactory` обрабатывает самые первые моменты работы приложения - до существования DI-контейнера и до активации любого `ZenjexBehaviour`.

### Дизайн с двумя рутинами

Фабрика предоставляет два корутин-метода, которые должны вызываться по порядку:

**1. `CreateLoadingScreenRoutine(onComplete)`**

Загружает и инстанциирует префаб загрузочного экрана через Addressables. GameObject помечается `DontDestroyOnLoad`. Компонент `ILoadScreen` передаётся через `onComplete`, чтобы вызывающий код мог зарегистрировать его в DI-контейнере *до* создания `GameInstance`.

**2. `CreateGameInstanceRoutine(onBeforeActivate, onComplete)`**

Загружает префаб `GameInstance`. Перед `Instantiate` вызывается `prefab.SetActive(false)` - это предотвращает вызов `Awake()` на компонентах `ZenjexBehaviour` до регистрации DI-биндингов. Коллбэк `onBeforeActivate` срабатывает с ещё неактивным инстансом, давая окно для регистрации оставшихся рантаймовых биндингов. Только после этого вызывается `go.SetActive(true)`, запуская все `Awake()` с полностью заполненным контейнером.

```
CreateLoadingScreenRoutine()
    │  Addressables.LoadAsync → Instantiate → DontDestroyOnLoad
    │  onComplete(ILoadScreen) → зарегистрировать в контейнере
    ▼
CreateGameInstanceRoutine()
    │  Addressables.LoadAsync → prefab.SetActive(false) → Instantiate
    │  onBeforeActivate(instance) → зарегистрировать рантаймовые биндинги
    │  go.SetActive(true) → ZenjexBehaviour.Awake() срабатывает
    ▼
GameInstance.Awake()
    │  IGameStateMachine резолвится → EnterState<BootstrapperState>()
```

### Зачем деактивировать префаб

Если бы `GameInstance` инстанциировался активным, Unity вызвал бы `Awake()` на каждом компоненте немедленно. Компоненты с `[Zenjex]`-полями в своём `Awake()` нашли бы `null`, потому что контейнер ещё не зарегистрировал нужные биндинги. Временная деактивация префаба прерывает цепочку Awake и даёт коду бутстрапа безопасное окно для завершения связывания.

<!-- 📸 Скриншот: компонент ProjectRootInstaller в иерархии сцены или префаб GameInstance в Project-окне -->
