[🇬🇧 English](Platform-and-SDKs-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Platform-and-SDKs-RU)

# Platform & SDKs

## Table of Contents
- [Distribution Targets](#distribution-targets)
- [Yandex Games SDK](#yandex-games-sdk)
- [Authentication & Player Profile](#authentication--player-profile)
- [Cloud Saves](#cloud-saves)
- [Yandex Ads SDK](#yandex-ads-sdk)
- [Build Configuration](#build-configuration)

---

## Distribution Targets

Lone Brawler ships on two platforms:

- **WebGL** — distributed through [Yandex Games](https://yandex.com/games), the primary channel. Full Yandex Games SDK integration is active.
- **Android** — distributed through Google Play, RuStore, and other Android storefronts. The Yandex Ads SDK handles monetisation; Yandex Games SDK features (cloud saves, auth) are not available outside the Yandex ecosystem.

The active SDK set is determined at build time by flags in `GameBuildData` rather than runtime platform detection, ensuring that unused SDK code is not compiled into the wrong build.

---

## Yandex Games SDK

The Yandex Games SDK (YG plugin) integrates the game with the Yandex Games platform. It covers four areas:

### Advertising

Interstitial and rewarded ads are served through the SDK. The game calls the YG API to show an ad and waits for a callback before resuming gameplay or granting a reward. `LiveProgressSync.OnQuitGame()` — a public parameterless method required by the SDK — is called by the plugin when the browser tab is about to close, triggering a synchronous final save.

### In-App Purchases

Purchases are processed through Yandex's payment system. The SDK handles the purchase flow and returns a receipt; the game then consumes the purchase server-side to unlock the corresponding content. The `UseAddSdk` flag in `GameBuildData` enables/disables this flow at build time.

### Cloud Saves

See [Cloud Saves](#cloud-saves) section below.

### Platform events

The SDK fires `OnQuitGame` when the browser page is unloaded. `LiveProgressSync` binds to this event to flush the final save synchronously before the page disappears.

---

## Authentication & Player Profile

The main menu contains a **Login button**. When tapped, it triggers the Yandex OAuth flow via the SDK.

On a successful authentication response:

1. The game sends a profile request to the Yandex server.
2. The server returns the player's **display name** and **avatar URL**.
3. The avatar is downloaded asynchronously and displayed alongside the name in the main menu UI.

On failure or if the player skips login, the game falls back to **guest mode**: local `PlayerPrefs` saves only, no cloud sync, no profile display. The gameplay itself is fully accessible in guest mode.

<!-- 📸 Screenshot: Main menu showing Login button, and the same menu after successful auth with player name and avatar -->

---

## Cloud Saves

When cloud saves are enabled (`UseCloudSave = true` in `GameBuildData`), `GameProgress` is synchronised with Yandex's cloud storage in addition to local `PlayerPrefs`.

### Save flow

`SaveLoadService.SaveProgress()` serialises `GameProgress` to JSON and writes it to `PlayerPrefs` as usual. If cloud saves are active, it additionally pushes the JSON to the Yandex cloud via the SDK's save API.

### Load flow

On session start, `LoadProgressState` first checks the Yandex cloud for a saved game. If a cloud save exists, it is deserialised and used as `GameProgress`. The cloud copy always wins over the local `PlayerPrefs` copy on conflict — this ensures progress made on one device is not overwritten by an older local save on another.

If the cloud request fails (offline, not authenticated), the load falls back to `PlayerPrefs` transparently.

### Autosave

`LiveProgressSync` autosaves every 5 seconds. When cloud saves are enabled, each autosave tick also pushes to the cloud.

<!-- 📸 Screenshot: Cloud save indicator in UI or GameBuildData inspector with UseCloudSave toggled -->

---

## Yandex Ads SDK

For Android builds distributed outside the Yandex Games ecosystem, the **Yandex Ads SDK** provides advertising monetisation. It supports banner, interstitial, and rewarded ad formats.

The SDK is activated by setting `UseAddSdk = true` in `GameBuildData`. When `false`, all Yandex Ads SDK code paths are bypassed — the same codebase produces a clean Yandex Games WebGL build and a separate Android build with ads, without conditional compilation scattered across gameplay code.

<!-- 📸 Screenshot: GameBuildData ScriptableObject in inspector showing UseAddSdk and UseCloudSave flags -->

---

## Build Configuration

All platform-specific settings live in the `GameBuildData` ScriptableObject:

| Field | Type | Purpose |
|---|---|---|
| `DebugConfiguration` | enum | `Development` (logs active) or `Shipping` (logs compiled out) |
| `TargetPlatform` | enum | `WebGL` or `Android` |
| `UseCloudSave` | bool | Enable Yandex cloud save sync |
| `UseAddSdk` | bool | Enable Yandex Ads SDK (Android storefronts) |

`FilteredEnumAttribute` is applied to both enum fields, stripping the `None` sentinel value from the Inspector dropdown so it cannot be selected accidentally.

The `DebugConfiguration` flag controls `GameLogger` output — in `Shipping` mode, all `#if DEVELOPMENT_BUILD || UNITY_EDITOR` blocks are compiled out, resulting in zero logging overhead in production builds.
