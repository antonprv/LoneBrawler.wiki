[🇬🇧 English](Inventory-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Inventory-RU)

# Инвентарь и хотбар

## Содержание
- [Модель данных](#модель-данных)
- [InventoryService](#inventoryservice)
- [InventorySlotView — drag & drop ячейка](#inventoryslotview--drag--drop-ячейка)
- [Сервисы drag & drop](#сервисы-drag--drop)
- [HotbarView](#hotbarview)
- [Система тултипов](#система-тултипов)
- [Сохранение и восстановление](#сохранение-и-восстановление)

---

## Модель данных

Персистентное состояние инвентаря хранится в `InventorySaveData`, который является полем `GameProgress`:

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

Размеры слотов определяются в рантайме из `InventorySystemConfig` (текущие значения: `InventorySize = 44`, `HotbarSize = 3`). `InitializeSlots()` предзаполняет оба списка пустыми инстансами `InventorySlotData`, поэтому списки всегда нужной длины — проверки на null-слоты в рантайме не требуются.

---

## InventoryService

`InventoryService` (реализующий `IInventoryService`) — авторитетное рантаймовое состояние инвентаря. Владеет массивами слотов в памяти и предоставляет реактивный API для подписки UI.

### Реактивные события

```csharp
Observable<int>  OnInventorySlotChanged   // срабатывает с slotIndex при изменении слота
Observable<int>  OnHotbarSlotChanged      // срабатывает с slotIndex при изменении слота хотбара
Observable<Unit> OnHotbarSelectionChanged // срабатывает при изменении SelectedHotbarIndex
```

UI-компоненты подписываются на эти observables вместо поллинга. При вызове `InventoryService.SetSlot()` обновляются данные в памяти и emitится соответствующее событие — соответствующий `InventorySlotView` вызывает `RefreshViewAsync()` в коллбэке подписки.

### Основные операции

```csharp
bool TryAddItem(BuffClassName buffClass, int count)  // false если инвентарь полон
void RemoveItem(int slotIndex, int count)
void MoveItem(int fromIndex, int toIndex, DragSource source)
void SelectHotbarSlot(int index)
InventorySaveData GetSaveData()  // снапшот для SaveLoadService
```

`TryAddItem` сначала ищет существующий слот с тем же `BuffClassName` и стакает поверх него. Если стекируемый слот не найден, заполняет первый пустой слот. Если оба варианта не сработали, возвращает `false`.

`MoveItem` обрабатывает все комбинации: инвентарь→инвентарь, хотбар→хотбар, инвентарь→хотбар и хотбар→инвентарь. Обмен с непустым целевым слотом поддерживается — предметы меняются местами, а не дропаются.

---

## InventorySlotView — drag & drop ячейка

`InventorySlotView` — `ZenjexBehaviour`, выступающий одновременно визуальной ячейкой и полным drag-and-drop обработчиком. Реализует полную цепочку drag Unity EventSystem:

```csharp
IBeginDragHandler  // подбирает предмет, показывает иконку перетаскивания, скрывает локальную
IDragHandler       // перемещает иконку к курсору/пальцу
IEndDragHandler    // очищает состояние drag если дроп не был завершён
IDropHandler       // получает дропнутый предмет, вызывает MoveItem
IPointerEnterHandler // показывает тултип
IPointerExitHandler  // скрывает тултип
IPointerClickHandler // обрабатывает клик для использования (активация хотбара)
```

### Асинхронная загрузка иконки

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

Иконки — это `AssetReference`-поля в `BuffStaticData`, загружаемые по требованию через Addressables. Спрайты иконок не загружаются пока слот реально не содержит этот предмет — потребление памяти пропорционально содержимому инвентаря, а не общему количеству предметов.

### Цветовая анимация выбора

`SetSelected()` вызывает `SwitchColor(background, selectedColor)`, запускающий LeanTween-твин цвета фоновой `Image` со скоростью `colorSwitchSpeed`. Переход плавный, а не мгновенный — даёт визуальную обратную связь при нажатии клавиш хотбара.

---

## Сервисы drag & drop

### DragDropService

Поддерживает текущее состояние drag: какой слот является источником, какой предмет перетаскивается, и enum `DragSource` (Inventory или Hotbar). Когда `IDropHandler.OnDrop` срабатывает на целевом слоте, вызывает `InventoryService.MoveItem` с индексом источника, индексом цели и типом источника.

### DragIconProvider

Управляет плавающим `GameObject`-иконки, следующим за курсором во время drag. При `IBeginDragHandler` иконка drag включается и позиционируется в курсоре. При `IDragHandler` отслеживает указатель каждый кадр. При `IEndDragHandler` или успешном `IDropHandler` снова скрывается.

Спрайт иконки drag соответствует иконке перетаскиваемого слота. На мобильных следует за тач-позицией; на ПК — за курсором мыши.

<!-- 📸 Скриншот: открытое окно инвентаря с предметом, перетаскиваемым между слотами -->

---

## HotbarView

`HotbarView` отображает полосу хотбара внизу экрана. Создаёт виды слотов хотбара через `IInventoryFactory.CreateHotbarElementAsync()` и подписывается на события `InventoryService`:

```csharp
_inventoryService.OnHotbarSlotChanged
    .Subscribe(OnSlotChanged)
    .AddTo(_disposables);

_inventoryService.OnHotbarSelectionChanged
    .Subscribe(_ => UpdateSelection())
    .AddTo(_disposables);
```

`HandleHotbarInput()` работает в `Update()` и поллит `IInputService.ActiveHotbar` — `KeyValuePair<int, bool>`, где ключ — индекс слота, значение — была ли нажата клавиша этого слота в текущем кадре. При нажатии вызывается `InventoryService.SelectHotbarSlot(index)`, что через `PlayerBuffConsumer` запускает `TryUseBuff`.

<!-- 📸 Скриншот: хотбар внизу экрана с иконками баффов -->

---

## Система тултипов

`ITooltipProvider` инжектируется в `InventorySlotView`. При `IPointerEnterHandler.OnPointerEnter` слот вызывает `_tooltipProvider.Show(buffData)`, отображающий тултип в мировом или экранном пространстве с именем и описанием баффа. При `IPointerExitHandler.OnPointerExit` вызывается `_tooltipProvider.Hide()`.

Тултип читает содержимое из `BuffStaticData` (имя, описание, иконка). Управляется теми же данными, загруженными через Addressables, что и иконка слота — отдельный ассет данных тултипа не нужен.

<!-- 📸 Скриншот: тултип над слотом инвентаря при наведении -->

---

## Сохранение и восстановление

`InventoryService` участвует в пайплайне сохранения через `GetSaveData()` и `LoadFromSaveData()`.

### Сохранение

`SaveLoadService.SaveProgress()` вызывает `_inventoryService.GetSaveData()` и присваивает результат `_progressService.Progress.Inventory`. Это берёт снапшот текущих in-memory массивов слотов.

### Восстановление

`LoadLevelState` вызывает `InventoryService.LoadFromSaveData(progress.Inventory)` после создания игрока. Восстанавливает содержимое слотов и `SelectedHotbarIndex`, затем emitит события изменения чтобы все виды слотов обновили иконки в первом кадре.

Выбор хотбара применяется до первого рендера, гарантируя немедленную подсветку правильного слота при загрузке.
