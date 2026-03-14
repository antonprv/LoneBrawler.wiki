[🇬🇧 English](Inventory-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Inventory-RU)

# Inventory & Hotbar

## Table of Contents
- [Data Model](#data-model)
- [InventoryService](#inventoryservice)
- [InventorySlotView — drag & drop cell](#inventoryslotview--drag--drop-cell)
- [Drag & Drop Services](#drag--drop-services)
- [HotbarView](#hotbarview)
- [Tooltip System](#tooltip-system)
- [Save & Restore](#save--restore)

---

## Data Model

The inventory's persistent state is stored in `InventorySaveData`, which is a field of `GameProgress`:

```csharp
[Serializable]
public class InventorySaveData
{
    public List<InventorySlotData> InventorySlots;
    public List<InventorySlotData> HotbarSlots;
    public int SelectedHotbarIndex;
}

[Serializable]
public class InventorySlotData
{
    public BuffClassName BuffClass;
    public int Count;
    public bool IsEmpty => BuffClass == BuffClassName.None || Count <= 0;
}
```

Slot counts are determined at runtime from `InventorySystemConfig` (currently `InventorySize = 44`, `HotbarSize = 3`). `InitializeSlots()` pre-fills both lists with empty `InventorySlotData` instances, so the lists are always the correct length — no null-slot checks are needed at runtime.

---

## InventoryService

`InventoryService` (implementing `IInventoryService`) is the authoritative runtime state of the inventory. It owns the slot arrays in memory and exposes a reactive API for UI to subscribe to.

### Reactive events

```csharp
Observable<int>  OnInventorySlotChanged  // fires with slotIndex when a slot changes
Observable<int>  OnHotbarSlotChanged     // fires with slotIndex when a hotbar slot changes
Observable<Unit> OnHotbarSelectionChanged // fires when SelectedHotbarIndex changes
```

UI components subscribe to these observables rather than polling. When `InventoryService.SetSlot()` is called, it updates the in-memory data and emits the appropriate event — the corresponding `InventorySlotView` calls `RefreshViewAsync()` in its subscription callback.

### Core operations

```csharp
bool TryAddItem(BuffClassName buffClass, int count)  // returns false if inventory is full
void RemoveItem(int slotIndex, int count)
void MoveItem(int fromIndex, int toIndex, DragSource source)
void SelectHotbarSlot(int index)
InventorySaveData GetSaveData()  // snapshot for SaveLoadService
```

`TryAddItem` first looks for an existing slot containing the same `BuffClassName` and stacks on top of it. If no stackable slot is found, it fills the first empty slot. If both fail, it returns `false`.

`MoveItem` handles all combinations: inventory→inventory, hotbar→hotbar, inventory→hotbar, and hotbar→inventory. Swapping with a non-empty target slot is supported — items are exchanged rather than dropped.

---

## InventorySlotView — drag & drop cell

`InventorySlotView` is a `ZenjexBehaviour` that serves as both a visual cell and a full drag-and-drop handler. It implements the complete Unity EventSystem drag chain:

```csharp
IBeginDragHandler  // picks up item, shows drag icon, hides local icon
IDragHandler       // moves drag icon to cursor/finger position
IEndDragHandler    // clears drag state if drop was not completed
IDropHandler       // receives the dropped item, calls MoveItem
IPointerEnterHandler // shows tooltip
IPointerExitHandler  // hides tooltip
IPointerClickHandler // handles click-to-use (hotbar activation)
```

### Async icon loading

```csharp
public async UniTask RefreshViewAsync()
{
    var slot = GetSlotData();
    if (slot == null || slot.IsEmpty) { SetEmpty(); return; }

    var buffData = await _buffDataService.ForBuffAsync(slot.BuffClass);
    icon.sprite = await _assetLoader.LoadAsync<Sprite>(buffData.Icon);
    countText.text = slot.Count > 1 ? slot.Count.ToString() : "";
}
```

Icon sprites are `AssetReference` fields in `BuffStaticData`, loaded on demand via Addressables. This means icon sprites are not loaded until a slot actually contains that item — memory footprint stays proportional to inventory contents, not total item count.

### Selection colour animation

`SetSelected()` calls `SwitchColor(background, selectedColor)`, which runs a `LeanTween`-driven colour tween on the background `Image` at `colorSwitchSpeed`. The transition is smooth rather than instant, giving visual feedback on hotbar key presses.

---

## Drag & Drop Services

### DragDropService

Maintains the current drag state: which slot is the source, what item is being dragged, and the `DragSource` enum (Inventory or Hotbar). When `IDropHandler.OnDrop` fires on a target slot, it calls `InventoryService.MoveItem` with the source index, target index, and source type.

### DragIconProvider

Manages the floating icon `GameObject` that follows the cursor during a drag. On `IBeginDragHandler`, the drag icon is enabled and positioned at the cursor. On `IDragHandler`, it tracks the pointer each frame. On `IEndDragHandler` or successful `IDropHandler`, it is hidden again.

The drag icon's sprite is set to match the dragged slot's icon. On mobile, the icon follows the touch position; on PC, it follows the mouse cursor.

<!-- 📸 Screenshot: Inventory window open with an item being dragged between slots -->

---

## HotbarView

`HotbarView` renders the hotbar strip at the bottom of the screen. It creates hotbar slot views via `IInventoryFactory.CreateHotbarElementAsync()` and subscribes to `InventoryService` events:

```csharp
_inventoryService.OnHotbarSlotChanged
    .Subscribe(OnSlotChanged)
    .AddTo(_disposables);

_inventoryService.OnHotbarSelectionChanged
    .Subscribe(_ => UpdateSelection())
    .AddTo(_disposables);
```

`HandleHotbarInput()` runs in `Update()` and polls `IInputService.ActiveHotbar` — a `KeyValuePair<int, bool>` where the key is the slot index and the value is whether that slot's key was pressed this frame. On press, `InventoryService.SelectHotbarSlot(index)` is called, which triggers `TryUseBuff` via `PlayerBuffConsumer`.

<!-- 📸 Screenshot: Hotbar at the bottom of the screen with buff icons -->

---

## Tooltip System

`ITooltipProvider` is injected into `InventorySlotView`. On `IPointerEnterHandler.OnPointerEnter`, the slot calls `_tooltipProvider.Show(buffData)`, which displays a world-space or screen-space tooltip with the buff's name and description. On `IPointerExitHandler.OnPointerExit`, `_tooltipProvider.Hide()` is called.

The tooltip reads its content from `BuffStaticData` (name, description, icon). It is driven by the same Addressables-loaded data as the slot icon, so no separate tooltip data asset is needed.

<!-- 📸 Screenshot: Tooltip appearing above an inventory slot on hover -->

---

## Save & Restore

`InventoryService` participates in the save pipeline through `GetSaveData()` and `LoadFromSaveData()`.

### Saving

`SaveLoadService.SaveProgress()` calls `_inventoryService.GetSaveData()` and assigns the result to `_progressService.Progress.Inventory`. This takes a snapshot of the current in-memory slot arrays.

### Restoring

`LoadLevelState` calls `InventoryService.LoadFromSaveData(progress.Inventory)` after the player is created. This restores slot contents and `SelectedHotbarIndex`, then emits change events so all slot views refresh their icons on the first frame.

The hotbar selection is applied before the first render, ensuring the correct slot appears highlighted immediately on load.
