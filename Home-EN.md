[🇬🇧 English](Home-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Home-RU)

# Lone Brawler · Wiki

A 3D action game built in Unity. The codebase covers the full production pipeline: gameplay systems, infrastructure, UI, data management, editor tooling, and an in-house math library — 442 C# files.

For a high-level overview of all systems, see the [README](../blob/main/README.md). This wiki documents every system in depth.

---

## Architecture & Infrastructure

| Article | What it covers |
|---|---|
| [Architecture](Architecture-EN) | Game State Machine with payload support, Addressables handle-caching layer, InstallerFactory two-phase bootstrap sequence |
| [Zenjex — DI Framework](Zenjex-EN) | Custom open-source DI framework built on Reflex: three injection passes with deduplication, fluent binding API, scene-scoped sub-containers, built-in editor debugger |
| [Platform & SDKs](Platform-and-SDKs-EN) | Yandex Games SDK (ads, IAP), player authentication & profile display, cloud save sync, Yandex Ads SDK for Android storefronts, build configuration |

---

## Gameplay

| Article | What it covers |
|---|---|
| [Gameplay Systems](Gameplay-EN) | Player component breakdown with damage and speed modifier APIs, enemy AI with delayed aggro and object pooling, reactive souls system, level teleportation with UTC stamping |
| [Buff System](Buff-System-EN) | BuffBase lifecycle and reactive state, all three activation types (Burst / Constant / Duration), all 6 concrete buff classes, full save & restore pipeline including partial-duration restoration |
| [Inventory & Hotbar](Inventory-EN) | InventorySaveData model, reactive InventoryService API, full drag & drop EventSystem chain, async Addressables icon loading, tooltip system |

---

## Data & Services

| Article | What it covers |
|---|---|
| [Save System](Save-System-EN) | GameProgress root object with all domain sections, SaveLoadService coordinator, IProgressReader / IProgressWriter flow, LiveProgressSync with Yandex page-unload hook, serialisable Dictionary and HashSet replacements |
| [Audio System](Audio-EN) | MusicPlayer with three auto-selected performance paths, crossfade with pre-loading, Fisher-Yates shuffle, SFX with randomised clip groups, reactive volume binding via ISoundService |

---

## UI & Frontend

| Article | What it covers |
|---|---|
| [UI & Frontend](UI-EN) | Addressables-based window system, Dev Console in full MVVM (4 layers, 14 commands), reactive HUD, world-space health bars, LeanTween-driven loading curtain |

---

## Tooling & Libraries

| Article | What it covers |
|---|---|
| [Editor Tooling](Editor-Tooling-EN) | Scene Switcher Overlay, Quick Look shortlist window, one-click Level Static Data collection, Scene Data Selector, manifest editors with validated dropdowns, Manual Save Editor base class |
| [Custom Libraries & Extensions](Custom-Libraries-EN) | FastMath with Quake III Fast Inverse Square Root and Burst backend, serialisable vector types with PropertyDrawers, UniTask nullable extensions, Functional/Array extensions, compile-stripped GameLogger |
| [Testing](Testing-EN) | ZenjexTestBootstrap minimal DI container for PlayMode, 53 test files across EditMode unit tests / PlayMode integration & smoke tests / Unity Performance Testing benchmarks |
