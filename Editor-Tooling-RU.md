[🇬🇧 English](Editor-Tooling-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Editor-Tooling-RU)

# Редакторный инструментарий

## Содержание
- [Scene Switcher Overlay](#scene-switcher-overlay)
- [Quick Look](#quick-look)
- [Level Static Data Editor](#level-static-data-editor)
- [Scene Data Selector](#scene-data-selector)
- [Манифесты и типизированные дропдауны](#манифесты-и-типизированные-дропдауны)
- [Кастомные редакторы Static Data](#кастомные-редакторы-static-data)
- [Конфигурация сборки](#конфигурация-сборки)
- [Документация соглашений по именованию](#документация-соглашений-по-именованию)
- [Manual Save Editor](#manual-save-editor)

---

## Scene Switcher Overlay

`SceneSwitcherOverlay` регистрируется прямо в тулбаре Unity SceneView с помощью атрибута `[Overlay(typeof(SceneView), "Scene Switcher", true)]`. Оверлей содержит один элемент `SceneSwitcherDropdown`.

Дропдаун читает все сцены из `EditorBuildSettings.scenes`, представляет их как всплывающее меню и открывает выбранную сцену через `EditorSceneManager.OpenScene()`. Навигация в меню File, Build Settings или Project-окно не требуется — один клик из любого места в SceneView.

<!-- 📸 Скриншот: дропдаун Scene Switcher в тулбаре SceneView -->

---

## Quick Look

`QuickLook` — стыкуемый `EditorWindow`, доступный через **Window → Quick Look**. Хранит личный шортлист часто используемых префабов и ScriptableObjects.

### Добавление ассетов

Ассеты можно добавить двумя способами:
- **Drag & drop** прямо в окно — `HandleDragAndDrop()` принимает drag-payload как `GameObject`, так и `ScriptableObject`.
- **Object Picker** — нажатие "Add New" открывает `EditorGUIUtility.ShowObjectPicker<GameObject>()`, выбранный объект добавляется по закрытию пикера.

Дубликаты молчаливо отклоняются — перед добавлением проверяется `_prefabs.Contains(obj)`.

### Персистентное хранилище

Текущий список сохраняется в ScriptableObject `QuickLookStaticData` по пути `Resources/Editor/QuickLook/QuickLookStaticData`. "Save File" вызывает `EditorUtility.SetDirty` + `AssetDatabase.SaveAssets()`. "Load File" перезагружает из того же ассета. Список переживает перезапуск редактора, поскольку хранится в ассете проекта, а не в EditorPrefs.

### Адаптивная сетка

Сетка кнопок авторефлоится по ширине окна:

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

При изменении размера окна колонки рефлоятся автоматически — до `MaxColumns = 5`, никогда не уже `MinButtonWidth = 60f` на кнопку.

<!-- 📸 Скриншот: окно Quick Look, пристыкованное в редакторе, с сеткой ярлыков префабов -->

---

## Level Static Data Editor

`LevelStaticDataEditor` — `CustomEditor` для ScriptableObject `LevelStaticData`. Заменяет стандартный инспектор структурированным видом, убирающим ручной ввод данных.

### Scene picker

Вместо сырого строкового поля `LevelKey` редактор показывает дропдаун, заполненный через `InspectorUtils.GetAllScenes()` из `EditorBuildSettings.scenes`. Выбор сцены из дропдауна записывает строку с именем — без опечаток, без устаревших имён.

### Collect All Data

Кнопка "Collect all data" последовательно вызывает три метода сбора:

**`CollectSpawners()`** — находит все компоненты `EnemySpawnMarker` в открытой сцене через `FindObjectsByType`. Для каждого маркера читает `UniqueId`, позицию, `EnemyTypeId` и количество, затем записывает `EnemySpawnerData` в список `EnemySpawners` ScriptableObject.

**`CollectTeleports()`** — находит все компоненты `TeleportMarker`, читает их `UniqueName`, целевой уровень, размер/позицию коллайдера и записывает записи `LevelTeleportData`.

**`CollectPlayerStart()`** — находит первый `GameObject` с тегом старта игрока и записывает его `Coordinates` в `PlayerStartCoordinates`.

После каждого сбора вызывается `EditorUtility.SetDirty(target)` и `AssetDatabase.SaveAssets()`. Изменения немедленно отражаются в системе контроля версий.

<!-- 📸 Скриншот: инспектор LevelStaticData с кнопками Collect и заполненным списком спаунеров -->

---

## Scene Data Selector

`SceneDataSelectorButton` — кнопка тулбара SceneView (добавляемая через `[Overlay]`), напрямую переводящая инспектор к ассету `LevelStaticData` для текущей открытой сцены.

При нажатии вызывает `StaticDataService.ForLevel(SceneManager.GetActiveScene().name)` и передаёт результат в `Selection.activeObject`. Инспектор немедленно показывает соответствующий ScriptableObject. Маппинг от имени сцены к ScriptableObject выполняется через `LevelsManifest`.

<!-- 📸 Скриншот: кнопка Scene Data Selector в тулбаре и соответствующий LevelStaticData в инспекторе -->

---

## Манифесты и типизированные дропдауны

### ManifestEditorBase

`ManifestEditorBase` — переиспользуемый базовый класс `CustomEditor` для всех манифест-ScriptableObjects. Рендерит каждую запись манифеста как пару ключ-значение, где ключ использует кастомный drawer.

Предоставляются два кастомных key-drawer:

**`SceneDropdownKeyDrawer`** — заменяет строковое ключевое поле дропдауном из всех сцен в Build Settings. Предотвращает невалидные имена сцен.

**`EnumDropdownKeyDrawer`** — заменяет int/string-ключевое поле типизированным enum-дропдауном. Предотвращает значения вне диапазона.

### Типы манифестов

| Манифест | Тип ключа | Тип значения | Использование |
|---|---|---|---|
| `LevelsManifest` | имя сцены | `AssetReference<LevelStaticData>` | Маппит сцены к их StaticData |
| `EnemyManifest` | enum `EnemyTypeId` | `AssetReference<EnemyStaticData>` | Предоставляет конфиги врагов при спауне |
| `BuffsManifest` | enum `BuffClassName` | `AssetReference<BuffStaticData>` | Предоставляет конфиги баффов в BuffFactory |
| `WindowsManifest` | enum `WindowTypeId` | `AssetReference<GameObject>` | Маппит типы окон к адресам префабов |
| `LevelMusicManifest` | имя сцены | `AssetReference<MusicPlaylist>` | Маппит сцены к их музыкальным плейлистам |

Все ассеты манифестов загружаются `StaticDataService` при запуске, их содержимое предоставляется через типизированные интерфейсы субсервисов (`IEnemyDataSubservice`, `IBuffDataSubservice` и т.д.).

<!-- 📸 Скриншот: инспектор BuffsManifest с enum-дропдаун ключами -->

---

## Кастомные редакторы Static Data

Большинство ScriptableObject `StaticData` имеют `CustomEditor`, наследующий `ManualSaveEditor`. Эти редакторы:

- Рендерят стандартный инспектор через `DrawDefaultInspectorWithManualSave()`
- Добавляют явную кнопку "Save", вызывающую `EditorUtility.SetDirty` + `AssetDatabase.SaveAssets()`
- Подавляют автосохранение при каждом изменении поля — изменения коммитятся только когда разработчик удовлетворён

**`EnemyStaticDataEditor`** добавляет превью атаки, отображающее радиус ближнего боя/снаряда как `Handles.DrawWireDisc`-гизмо в SceneView при выборе ассета.

**`BuffStaticDataEditor`** рендерит список `BuffParameters` как именованную таблицу ключ-значение с валидацией — предупреждает если имя параметра пустое или float-значение ровно ноль (обычно признак неправильной конфигурации).

**`AttackPresetStaticDataEditor`** показывает радиус атаки, дальность и `MaxEnemiesHit` как числовые и визуальные метки, с кнопкой "Test in Scene" для создания временной сферы визуализации.

---

## Конфигурация сборки

`GameBuildDataEditor` — `CustomEditor` для `GameBuildData`. Он:

- Рендерит `DebugConfiguration` и `TargetPlatform` как дропдауны, отфильтрованные `FilteredEnumAttribute` (сентинел `None` не появляется).
- Отображает булевы `UseCloudSave` и `UseAddSdk` как чётко подписанные переключатели с описательным help-текстом.
- Добавляет кнопку "Apply to Player Settings", синхронизирующую `TargetPlatform` с реальным Unity `BuildTarget` и устанавливающую `Development Build` в `BuildOptions` в соответствии с `DebugConfiguration`.

<!-- 📸 Скриншот: инспектор GameBuildData с полным редакторным UI -->

---

## Документация соглашений по именованию

`NamingConvention` — ScriptableObject (`CreateAssetMenu`), хранящий гайд по соглашениям об именовании проекта как rich-text строку `TextArea`. Доступен через **Assets → Create → Documentation → Naming Convention**.

В инспекторе полный гайд рендерится в прокручиваемом `TextArea` с жирными заголовками и курсивными примечаниями. Гайд документирует:

- Префиксы префабов: `P_`, `P_V_`, `PA_`, `PAV_`, `PP_`, `PAI_`, `PUI_`
- Суффиксы UI-элементов: `_CNT`, `_BTN`, `_BG`, `_TXT`, `_IMG`

`NamingConventionEditor` добавляет подсветку синтаксиса — сканирует текст на известные префиксы и рендерит их отдельным цветом, облегчая беглое чтение гайда.

---

## Manual Save Editor

`ManualSaveEditor` — базовый класс, от которого наследует большинство редакторов Static Data. Добавляет кнопку "Save Asset" в нижнюю часть любого инспектора:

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

Без этого изменения полей ScriptableObject в инспекторе сохраняются только при автосохранении Unity. Явная кнопка Save даёт разработчикам контроль над моментом коммита изменений — важно когда несколько дизайнеров редактируют ассеты одновременно и используют систему контроля версий.
