[🇬🇧 English](Editor-Tooling-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Editor-Tooling-RU)

# Editor Tooling

## Table of Contents
- [Scene Switcher Overlay](#scene-switcher-overlay)
- [Quick Look](#quick-look)
- [Level Static Data Editor](#level-static-data-editor)
- [Scene Data Selector](#scene-data-selector)
- [Manifests & Typed Dropdowns](#manifests--typed-dropdowns)
- [Static Data Custom Editors](#static-data-custom-editors)
- [Build Configuration](#build-configuration)
- [Naming Convention Doc](#naming-convention-doc)
- [Manual Save Editor](#manual-save-editor)

---

## Scene Switcher Overlay

`SceneSwitcherOverlay` registers itself directly in the Unity SceneView toolbar using the `[Overlay(typeof(SceneView), "Scene Switcher", true)]` attribute. The overlay contains a single `SceneSwitcherDropdown` element.

The dropdown reads all scenes from `EditorBuildSettings.scenes`, presents them as a popup menu, and opens the selected scene with `EditorSceneManager.OpenScene()`. No navigation to File menu, Build Settings, or the Project window is required — one click from anywhere in the SceneView.

<!-- 📸 Screenshot: Scene Switcher dropdown visible in the SceneView toolbar -->

---

## Quick Look

`QuickLook` is a dockable `EditorWindow` accessible via **Window → Quick Look**. It stores a personal shortlist of frequently accessed prefabs and ScriptableObjects.

### Adding assets

Assets can be added in two ways:
- **Drag & drop** directly into the window — `HandleDragAndDrop()` accepts both `GameObject` and `ScriptableObject` drag payloads.
- **Object Picker** — clicking "Add New" opens `EditorGUIUtility.ShowObjectPicker<GameObject>()`, and the selected object is added when the picker closes.

Duplicates are silently rejected — `_prefabs.Contains(obj)` is checked before adding.

### Persistent storage

The current list is saved to a `QuickLookStaticData` ScriptableObject at `Resources/Editor/QuickLook/QuickLookStaticData`. "Save File" calls `EditorUtility.SetDirty` + `AssetDatabase.SaveAssets()`. "Load File" reloads from the same asset. The list survives editor restarts because it lives in a project asset, not in EditorPrefs.

### Adaptive grid layout

The button grid auto-reflows based on window width:

```csharp
private int CalculateColumnsCountBasedOnWindowWidth()
{
    float availableWidth = position.width - (WindowEdgePadding * 2) - scrollbarWidth;
    for (int columns = MaxColumns; columns >= 1; columns--)
    {
        float widthPerButton = (availableWidth - (columns - 1) * SpacingBetweenButtons) / columns;
        if (widthPerButton >= MinButtonWidth)
            return columns;
    }
    return 1;
}
```

As the window is resized, columns reflow automatically — up to `MaxColumns = 5`, never narrower than `MinButtonWidth = 60f` per button.

<!-- 📸 Screenshot: Quick Look window docked in the editor with a grid of prefab shortcuts -->

---

## Level Static Data Editor

`LevelStaticDataEditor` is a `CustomEditor` for `LevelStaticData` ScriptableObjects. It replaces the default inspector with a structured view that removes manual data-entry friction.

### Scene picker

Instead of a raw string field for `LevelKey`, the editor shows a dropdown populated by `InspectorUtils.GetAllScenes()`, which reads `EditorBuildSettings.scenes`. Selecting a scene from the dropdown writes its name string — no typos, no stale names.

### Collect All Data

The "Collect all data" button calls three collection methods in sequence:

**`CollectSpawners()`** — finds all `EnemySpawnMarker` components in the currently open scene using `FindObjectsByType`. For each marker, it reads the `UniqueId`, position, `EnemyTypeId`, and count, then writes an `EnemySpawnerData` into the ScriptableObject's `EnemySpawners` list.

**`CollectTeleports()`** — finds all `TeleportMarker` components, reads their `UniqueName`, target level, and collider size/position, and writes `LevelTeleportData` entries.

**`CollectPlayerStart()`** — finds the first `GameObject` tagged with the player-start tag and writes its `Coordinates` into `PlayerStartCoordinates`.

After each collection, `EditorUtility.SetDirty(target)` is called and `AssetDatabase.SaveAssets()` is invoked. Any changes are immediately reflected in version control.

<!-- 📸 Screenshot: LevelStaticData inspector with the Collect buttons and populated spawner list -->

---

## Scene Data Selector

`SceneDataSelectorButton` is a SceneView toolbar button (added via `[Overlay]`) that navigates the Inspector directly to the `LevelStaticData` asset for the currently open scene.

On click, it calls `StaticDataService.ForLevel(SceneManager.GetActiveScene().name)` and passes the result to `Selection.activeObject`. The Inspector immediately shows the relevant ScriptableObject. Mapping from scene name to ScriptableObject is done through `LevelsManifest`.

<!-- 📸 Screenshot: Scene Data Selector button in toolbar, and the resulting LevelStaticData shown in Inspector -->

---

## Manifests & Typed Dropdowns

### ManifestEditorBase

`ManifestEditorBase` is a reusable `CustomEditor` base class for all manifest ScriptableObjects. It renders each manifest entry as a key-value pair where the key uses a custom drawer.

Two custom key drawers are provided:

**`SceneDropdownKeyDrawer`** — replaces a string key field with a dropdown of all scenes in Build Settings. Prevents invalid scene names.

**`EnumDropdownKeyDrawer`** — replaces an int/string key field with a typed enum dropdown. Prevents out-of-range values.

### Manifest types

| Manifest | Key type | Value type | Usage |
|---|---|---|---|
| `LevelsManifest` | scene name | `AssetReference<LevelStaticData>` | Maps scenes to their StaticData |
| `EnemyManifest` | `EnemyTypeId` enum | `AssetReference<EnemyStaticData>` | Provides enemy configs at spawn time |
| `BuffsManifest` | `BuffClassName` enum | `AssetReference<BuffStaticData>` | Provides buff configs to BuffFactory |
| `WindowsManifest` | `WindowTypeId` enum | `AssetReference<GameObject>` | Maps window types to prefab addresses |
| `LevelMusicManifest` | scene name | `AssetReference<MusicPlaylist>` | Maps scenes to their music playlists |

All manifest assets are loaded by `StaticDataService` at startup and their contents are served through typed subservice interfaces (`IEnemyDataSubservice`, `IBuffDataSubservice`, etc.).

<!-- 📸 Screenshot: BuffsManifest inspector showing enum dropdown keys -->

---

## Static Data Custom Editors

Most `StaticData` ScriptableObjects have a `CustomEditor` that extends `ManualSaveEditor`. These editors:

- Render the default inspector via `DrawDefaultInspectorWithManualSave()`
- Add an explicit "Save" button that calls `EditorUtility.SetDirty` + `AssetDatabase.SaveAssets()`
- Suppress auto-save on every field change — changes are only committed when the developer is satisfied

**`EnemyStaticDataEditor`** adds an attack preview that shows the melee/projectile radius as a `Handles.DrawWireDisc` gizmo in the SceneView when the asset is selected.

**`BuffStaticDataEditor`** renders the `BuffParameters` list as a named key-value table with validation — it warns if a parameter name is empty or if a float value is exactly zero (which usually indicates a misconfiguration).

**`AttackPresetStaticDataEditor`** shows the attack radius, range, and `MaxEnemiesHit` as numeric and visual labels, with a "Test in Scene" button that creates a temporary visualization sphere.

---

## Build Configuration

`GameBuildDataEditor` is a `CustomEditor` for `GameBuildData`. It:

- Renders `DebugConfiguration` and `TargetPlatform` as dropdowns filtered by `FilteredEnumAttribute` (the `None` sentinel value does not appear).
- Shows the `UseCloudSave` and `UseAddSdk` bools as clearly labelled toggles with descriptive help text.
- Adds a "Apply to Player Settings" button that syncs `TargetPlatform` to the actual Unity `BuildTarget` and sets `Development Build` in `BuildOptions` to match `DebugConfiguration`.

<!-- 📸 Screenshot: GameBuildData inspector with the full editor UI -->

---

## Naming Convention Doc

`NamingConvention` is a ScriptableObject (`CreateAssetMenu`) that stores the project's naming convention guide as a rich-text `TextArea` string. It is accessible via **Assets → Create → Documentation → Naming Convention**.

In the Inspector, the full guide is rendered in a scrollable `TextArea` with bold headings and italicised notes. The guide documents:

- Prefab prefixes: `P_`, `P_V_`, `PA_`, `PAV_`, `PP_`, `PAI_`, `PUI_`
- UI element suffixes: `_CNT`, `_BTN`, `_BG`, `_TXT`, `_IMG`

`NamingConventionEditor` adds syntax highlighting — it scans the text for known prefixes and renders them in a distinct colour, making the guide easier to scan.

---

## Manual Save Editor

`ManualSaveEditor` is the base class that most Static Data editors inherit from. It adds a "Save Asset" button to the bottom of any inspector:

```csharp
protected void DrawDefaultInspectorWithManualSave()
{
    DrawDefaultInspector();
    if (GUILayout.Button("Save Asset"))
    {
        EditorUtility.SetDirty(target);
        AssetDatabase.SaveAssets();
    }
}
```

Without this, changes to ScriptableObject fields in the Inspector are only saved when Unity auto-saves the project. The explicit Save button gives developers control over when changes are committed — important when multiple designers are editing assets concurrently and using version control.
