[🇬🇧 English](UI-EN) &nbsp;|&nbsp; [🇷🇺 Русский](UI-RU)

# UI & Frontend

## Table of Contents
- [Window System](#window-system)
- [Dev Console — MVVM](#dev-console--mvvm)
- [HUD](#hud)
- [Health Bars & Damage Popups](#health-bars--damage-popups)
- [Loading Screen](#loading-screen)
- [Platform Adapters](#platform-adapters)

---

## Window System

### WindowService

`WindowService` (implementing `IWindowService`) is the single entry point for opening UI windows. It receives `IUIFactory` via constructor injection and delegates all creation work to it.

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

### UIFactory & Addressables

`IUIFactory` creates windows by loading their prefabs on demand through Addressables. Window prefabs are mapped in `WindowsManifest` — a ScriptableObject registry that maps `WindowTypeId` enum values to `AssetReference` entries. This means no window prefab is in memory until `Open()` is called for it.

`ConstructorContext.FromButton` passes the opening button's `RectTransform` to the window factory, allowing windows to animate from the button position if needed.

### WindowBase

`WindowBase` is the abstract base class for all windows. It provides `Open()` / `Close()` with LeanTween-driven scale/fade animations, and `DestroyOnClose()` to release the Addressables handle when the window is dismissed.

Supported window types: `Shop`, `Inventory`, `MainMenu`, `Credits`.

<!-- 📸 Screenshot: Inventory or Shop window open in-game -->

---

## Dev Console — MVVM

The developer console is the most architecturally complex UI component in the project. It is split into four layers following strict MVVM separation.

### Model layer

**`ConsoleState`** — owns the message list (`List<string>`) and the active filter string. Exposes `AddMessage(string, ConsoleMessageType)`, `ClearMessages()`, `SetFilter(string)`, and `IReadOnlyList<string> FilteredMessages`. Filtering is applied lazily on read, not on write.

**`CommandHistory`** — a circular buffer of previously executed command strings. Exposes `NavigateUp()` and `NavigateDown()` to walk through history, and `Push(string)` to add an entry. Duplicate consecutive entries are deduplicated.

**`MobileKeyboard`** — platform abstraction that wraps `TouchScreenKeyboard`. On desktop this is a no-op; on mobile it manages keyboard open/close lifecycle.

### ViewModel layer

**`ConsoleViewModel`** — coordinates all model mutations and exposes the current state to the View layer:

```csharp
public IReadOnlyList<string> Messages => _state.FilteredMessages;
public string InputText { get; private set; }
public bool IsVisible { get; private set; }

public void Submit()     // parses input, adds to history, dispatches to IDevConsole
public void ToggleVisibility()
public void NavigateHistory(bool up)
```

The ViewModel does not reference any Unity UI types — it operates only on C# data, making it fully unit-testable without a running Unity scene.

### View layer

**`ConsoleRenderer`** — renders the entire console UI using IMGUI (`GUILayout`). It draws a header, a scrollable message area, and an input text field. The scroll position is managed by `ScrollDragHandler`, which intercepts touch drag events on mobile and translates them into `Vector2` scroll deltas for `GUILayout.BeginScrollView`.

**`ConsoleStyles`** — caches all `GUIStyle` instances (box, label, text field, scroll view). GUIStyle creation is expensive; caching eliminates allocation on every `OnGUI` frame.

**`PlatformService`** — provides `IsMobile` and `GetConsoleRootRect()`. On mobile, the console rect is offset upward to avoid the soft keyboard. On desktop, it fills the top 40% of the screen.

### Controller layer

**`DevConsoleController`** — a `ZenjexBehaviour` `MonoBehaviour` that wires the ViewModel to the View. It calls `ConsoleRenderer.Render()` from `OnGUI()`, forwards Unity Input events (keyboard open/close, submit key) to the ViewModel, and manages `MobileKeyboard` lifecycle.

**`ConsoleButtonController`** — a separate `MonoBehaviour` placed on the mobile toggle button. On tap it calls `ViewModel.ToggleVisibility()`.

### Available commands

| Command | Usage | Effect |
|---|---|---|
| `clear` | `clear` | Clears the message list |
| `help` | `help` | Lists all registered commands |
| `filter` | `filter <text>` | Filters visible messages by text |
| `toggle_unity_logs` | `toggle_unity_logs` | Enables/disables Unity Debug.Log forwarding |
| `export_logs` | `export_logs` | Exports log history to a file |
| `log_stats` | `log_stats` | Prints current FPS, memory usage |
| `set_fps` | `set_fps <value>` | Sets `Application.targetFrameRate` |
| `stat_fps` | `stat_fps` | Toggles on-screen FPS counter |
| `add_souls` | `add_souls <amount>` | Adds souls to the player balance |
| `load_level` | `load_level <levelName>` | Saves current progress and loads the named level |
| `quit_to_menu` | `quit_to_menu` | Returns to the main menu |
| `pause_game` | `pause_game` | Toggles `Time.timeScale` between 0 and 1 |
| `reset_game` | `reset_game` | Clears all save data and restarts |
| `warp_player` | `warp_player <x> <y> <z>` | Teleports the player to world coordinates |

<!-- 📸 Screenshot: Dev console open in-game showing command output -->

---

## HUD

`HudView` is a `ZenjexBehaviour` that manages the in-game heads-up display. It holds references to the souls counter label, health bar, and hotbar. On `OnAwake()` it subscribes to `ISoulsTrackerService.SoulsRP` and updates the counter text reactively.

The HUD subscribes to player health via `IHealth.HealthRP` and drives the health bar fill amount. No polling occurs — every update is push-based from reactive properties.

<!-- 📸 Screenshot: HUD layout in-game showing health bar, souls counter, and hotbar -->

---

## Health Bars & Damage Popups

### HealthBar

`HealthBar` is a world-space UI element attached to a character. `LookAtCamera` rotates the bar to always face the main camera. Health changes drive the `Image.fillAmount` via a subscription to `IHealth.HealthRP`.

Enemy health bars are shown only when the enemy is damaged or in combat — they fade out when the enemy is at full health. `LeanTween` drives the fade animation.

### TextPopup

`TextPopup` spawns floating text above a character on events like damage taken, heal, or soul collection. Text moves upward and fades using `LeanTween`, then the `GameObject` is returned to a pool. Font size and colour are set per popup type (damage = red, heal = green, souls = yellow).

<!-- 📸 Screenshot: Enemy health bar and floating damage numbers in combat -->

---

## Loading Screen

`LoadingCurtain` (implementing `ILoadScreen`) is a full-screen overlay used during scene transitions. It provides `Show()` and `Hide()` methods, both driven by `LeanTween` alpha tweens on a `CanvasGroup`. `Show()` blocks input while the curtain is visible.

The curtain is instantiated by `InstallerFactory.CreateLoadingScreenRoutine()` and marked `DontDestroyOnLoad`, so it persists across all scene loads and is never destroyed during a session.

<!-- 📸 Screenshot: Loading screen curtain transitioning between scenes -->

---

## Platform Adapters

### HideButtonsOnPC

`HideButtonsOnPC` is a simple `MonoBehaviour` that checks `Application.isMobilePlatform` on `Awake()` and disables a list of mobile-only UI `GameObject`s (virtual joystick, touch buttons, etc.) on desktop builds. No Update loop — single `Awake()` call.

### CloudSaveSystemButton

`CloudSaveSystemButton` is a UI button component that initiates a manual cloud save push on tap. It disables itself while the async push is in progress to prevent double-taps, then re-enables on completion or error.
