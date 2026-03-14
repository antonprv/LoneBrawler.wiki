[🇬🇧 English](UI-EN) &nbsp;|&nbsp; [🇷🇺 Русский](UI-RU)

# UI и фронтенд

## Содержание
- [Оконная система](#оконная-система)
- [Dev Console — MVVM](#dev-console--mvvm)
- [HUD](#hud)
- [Шкалы здоровья и попапы урона](#шкалы-здоровья-и-попапы-урона)
- [Экран загрузки](#экран-загрузки)
- [Адаптеры платформы](#адаптеры-платформы)

---

## Оконная система

### WindowService

`WindowService` (реализующий `IWindowService`) — единственная точка входа для открытия UI-окон. Получает `IUIFactory` через конструкторную инъекцию и делегирует всю работу по созданию ей.

```csharp
public void Open(WindowTypeId typeId, Button openButton)
{
    switch (typeId)
    {
        case WindowTypeId.Shop:
            _uiFactory.CreateWindow(typeId, openButton, ConstructorContext.FromButton).Forget();
            break;
        case WindowTypeId.Inventory:
            _uiFactory.CreateWindow(typeId, openButton, ConstructorContext.FromButton).Forget();
            break;
        // ...
    }
}
```

### UIFactory и Addressables

`IUIFactory` создаёт окна, загружая их префабы по требованию через Addressables. Префабы окон маппируются в `WindowsManifest` — ScriptableObject-реестре, сопоставляющем значения enum `WindowTypeId` с записями `AssetReference`. Это значит, что префаб окна не находится в памяти пока для него не вызван `Open()`.

`ConstructorContext.FromButton` передаёт `RectTransform` открывающей кнопки в фабрику окна, позволяя окнам при необходимости анимироваться из позиции кнопки.

### WindowBase

`WindowBase` — абстрактный базовый класс для всех окон. Предоставляет `Open()` / `Close()` с LeanTween-анимациями масштаба/прозрачности и `DestroyOnClose()` для освобождения Addressables-хэндла при закрытии окна.

Поддерживаемые типы окон: `Shop`, `Inventory`, `MainMenu`, `Credits`.

<!-- 📸 Скриншот: открытое окно инвентаря или магазина в игре -->

---

## Dev Console — MVVM

Консоль разработчика — архитектурно наиболее сложный UI-компонент проекта. Разбита на четыре слоя в соответствии со строгим MVVM-разделением.

### Слой Model

**`ConsoleState`** — владеет списком сообщений (`List<string>`) и строкой активного фильтра. Предоставляет `AddMessage(string, ConsoleMessageType)`, `ClearMessages()`, `SetFilter(string)` и `IReadOnlyList<string> FilteredMessages`. Фильтрация применяется лениво при чтении, а не при записи.

**`CommandHistory`** — кольцевой буфер ранее выполненных строк команд. Предоставляет `NavigateUp()` и `NavigateDown()` для прохода по истории и `Push(string)` для добавления записи. Последовательные дублирующиеся записи дедуплицируются.

**`MobileKeyboard`** — платформенная абстракция, оборачивающая `TouchScreenKeyboard`. На десктопе это no-op; на мобильных управляет жизненным циклом открытия/закрытия клавиатуры.

### Слой ViewModel

**`ConsoleViewModel`** — координирует все мутации модели и предоставляет текущее состояние слою View:

```csharp
public IReadOnlyList<string> Messages => _state.FilteredMessages;
public string InputText { get; private set; }
public bool IsVisible { get; private set; }

public void Submit()          // парсит ввод, добавляет в историю, диспатчит в IDevConsole
public void ToggleVisibility()
public void NavigateHistory(bool up)
```

ViewModel не ссылается ни на какие типы Unity UI — работает только с C#-данными, что делает его полностью unit-тестируемым без работающей Unity-сцены.

### Слой View

**`ConsoleRenderer`** — рендерит весь UI консоли через IMGUI (`GUILayout`). Рисует заголовок, скроллируемую область сообщений и текстовое поле ввода. Позиция скролла управляется `ScrollDragHandler`, перехватывающим тач-drag-события на мобильных и переводящим их в `Vector2`-дельты скролла для `GUILayout.BeginScrollView`.

**`ConsoleStyles`** — кеширует все инстансы `GUIStyle` (box, label, text field, scroll view). Создание GUIStyle дорого; кеширование исключает аллокации в каждом кадре `OnGUI`.

**`PlatformService`** — предоставляет `IsMobile` и `GetConsoleRootRect()`. На мобильных прямоугольник консоли смещён вверх чтобы избежать перекрытия с экранной клавиатурой. На десктопе занимает верхние 40% экрана.

### Слой Controller

**`DevConsoleController`** — `ZenjexBehaviour` `MonoBehaviour`, связывающий ViewModel с View. Вызывает `ConsoleRenderer.Render()` из `OnGUI()`, пробрасывает события Unity Input (открытие/закрытие клавиатуры, клавиша submit) во ViewModel и управляет жизненным циклом `MobileKeyboard`.

**`ConsoleButtonController`** — отдельный `MonoBehaviour` на кнопке мобильного переключения. При нажатии вызывает `ViewModel.ToggleVisibility()`.

### Доступные команды

| Команда | Использование | Эффект |
|---|---|---|
| `clear` | `clear` | Очищает список сообщений |
| `help` | `help` | Выводит список всех зарегистрированных команд |
| `filter` | `filter <text>` | Фильтрует видимые сообщения по тексту |
| `toggle_unity_logs` | `toggle_unity_logs` | Включает/отключает пробрасывание Unity Debug.Log |
| `export_logs` | `export_logs` | Экспортирует историю логов в файл |
| `log_stats` | `log_stats` | Выводит текущий FPS, потребление памяти |
| `set_fps` | `set_fps <value>` | Устанавливает `Application.targetFrameRate` |
| `stat_fps` | `stat_fps` | Переключает on-screen FPS-счётчик |
| `add_souls` | `add_souls <amount>` | Добавляет души к балансу игрока |
| `load_level` | `load_level <levelName>` | Сохраняет прогресс и загружает указанный уровень |
| `quit_to_menu` | `quit_to_menu` | Возвращает в главное меню |
| `pause_game` | `pause_game` | Переключает `Time.timeScale` между 0 и 1 |
| `reset_game` | `reset_game` | Удаляет все данные сохранений и перезапускает |
| `warp_player` | `warp_player <x> <y> <z>` | Телепортирует игрока в мировые координаты |

<!-- 📸 Скриншот: консоль разработчика открыта в игре с выводом команд -->

---

## HUD

`HudView` — `ZenjexBehaviour`, управляющий игровым HUD. Содержит ссылки на счётчик душ, шкалу здоровья и хотбар. В `OnAwake()` подписывается на `ISoulsTrackerService.SoulsRP` и реактивно обновляет текст счётчика.

HUD подписывается на здоровье игрока через `IHealth.HealthRP` и управляет заполнением шкалы здоровья. Поллинга нет — каждое обновление push-based из реактивных свойств.

<!-- 📸 Скриншот: HUD в игре с шкалой здоровья, счётчиком душ и хотбаром -->

---

## Шкалы здоровья и попапы урона

### HealthBar

`HealthBar` — UI-элемент в мировом пространстве, прикреплённый к персонажу. `LookAtCamera` вращает полосу чтобы она всегда была обращена к главной камере. Изменения здоровья управляют `Image.fillAmount` через подписку на `IHealth.HealthRP`.

Шкалы здоровья врагов показываются только когда враг получил урон или в бою — угасают когда враг с полным здоровьем. Анимация угасания управляется `LeanTween`.

### TextPopup

`TextPopup` спаунит плавающий текст над персонажем при событиях: полученный урон, лечение, сбор душ. Текст движется вверх и затухает через `LeanTween`, затем `GameObject` возвращается в пул. Размер шрифта и цвет задаются per-тип попапа (урон = красный, лечение = зелёный, души = жёлтый).

<!-- 📸 Скриншот: шкала здоровья врага и плавающие числа урона в бою -->

---

## Экран загрузки

`LoadingCurtain` (реализующий `ILoadScreen`) — полноэкранное перекрытие при переходах между сценами. Предоставляет методы `Show()` и `Hide()`, оба управляемые LeanTween alpha-твинами на `CanvasGroup`. `Show()` блокирует ввод пока шторка видима.

Шторка инстанциируется в `InstallerFactory.CreateLoadingScreenRoutine()` и помечается `DontDestroyOnLoad`, поэтому переживает все загрузки сцен и никогда не уничтожается в течение сессии.

<!-- 📸 Скриншот: шторка загрузки при переходе между сценами -->

---

## Адаптеры платформы

### HideButtonsOnPC

`HideButtonsOnPC` — простой `MonoBehaviour`, проверяющий `Application.isMobilePlatform` в `Awake()` и отключающий список mobile-only UI `GameObject`-ов (виртуальный джойстик, тач-кнопки и т.д.) на десктопных сборках. Без Update-цикла — единственный вызов `Awake()`.

### CloudSaveSystemButton

`CloudSaveSystemButton` — UI-кнопка, инициирующая ручной push облачного сохранения по нажатию. Отключает себя пока асинхронный push выполняется, предотвращая двойные нажатия, затем включается по завершению или ошибке.
