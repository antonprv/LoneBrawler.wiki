[🇬🇧 English](Audio-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Audio-RU)

# Аудиосистема

## Содержание
- [Обзор](#обзор)
- [MusicPlayer](#musicplayer)
- [TrackSequencer и shuffle](#tracksequencer-и-shuffle)
- [TrackLoader и кеширование](#trackloader-и-кеширование)
- [Fader](#fader)
- [Звуковые эффекты](#звуковые-эффекты)
- [SoundService — привязка громкости](#soundservice--привязка-громкости)
- [MenuButtonSound](#menubuttonsound)

---

## Обзор

Аудиосистема состоит из двух независимых подсистем:

- **Музыка** — полностью асинхронный многотрековый плеер с кросфейдом, shuffle и поддержкой плейлистов per-уровень.
- **SFX** — компонентный список звуков, маппированный на рандомизированные группы аудиоклипов.

Обе подсистемы читают громкость из реактивных свойств `ISoundService`, поэтому единственный слайдер настроек обновляет всё активное аудио в реальном времени.

---

## MusicPlayer

`MusicPlayer` — `ZenjexBehaviour`, управляющий фоновой музыкой. Работает на двух слотах `AudioSource` — `activeSource` и `stagingSource` — меняющихся ролями после каждого кросфейда.

### Три пути выполнения

Плеер автоматически выбирает один из трёх путей в зависимости от загруженного плейлиста:

| Состояние плейлиста | Путь | Что происходит |
|---|---|---|
| Пустой / null | No-op | Все публичные методы сразу возвращают управление; ничего не загружается |
| Один трек | Нативный loop | `AudioSource.loop = true`; кросфейд и авто-переход обходятся |
| Несколько треков | Crossfade loop | Следующий клип предзагружается через Addressables; авто-переход с кросфейдом |

Оптимизация для одного трека важна для музыки уровней с одним длинным ambient-треком — делегирует лупинг движку с нулевыми накладными расходами на кадр.

### Play / Stop / CrossfadeTo

```csharp
public async UniTask Play()                                // fade in из тишины
public async UniTask Stop()                                // fade out в тишину
public async UniTask CrossfadeTo(MusicPlaylist playlist)   // кросфейд к новому плейлисту
```

Все три — `async UniTask`-методы. Каждый вызов `Play()` или `CrossfadeTo()` запускает новую сессию `CancellationTokenSource` — любая выполняющаяся операция (fade, crossfade) отменяется до начала новой, предотвращая перекрывающиеся асинхронные операции.

### Цикл авто-перехода

Для многотрековых плейлистов после завершения fade-in `Play()` в фоне запускается `AutoAdvanceLoop` как `UniTask`. Он мониторит `activeSource.time` и — когда оставшееся время воспроизведения равно `crossfadeDuration` — запускает кросфейд к следующему треку. Во время кросфейда следующий трек загружается в `stagingSource`, его громкость нарастает с 0 до цели, пока `activeSource` затухает. По завершении кросфейда источники меняются ролями (`activeSource ↔ stagingSource`), и следующий трек немедленно предзагружается для следующего цикла.

### Конфигурация

ScriptableObject `MusicPlayerConfig` управляет всеми таймингами:

| Поле | По умолчанию | Назначение |
|---|---|---|
| `fadeInDuration` | 1.5 с | Время нарастания громкости с 0 до цели в `Play()` |
| `fadeOutDuration` | 1.5 с | Время спада громкости до 0 в `Stop()` |
| `crossfadeDuration` | 2 с | Время перекрытия уходящего и входящего треков |

<!-- 📸 Скриншот: компонент MusicPlayer в инспекторе с обоими AudioSource -->

---

## TrackSequencer и shuffle

`TrackSequencer` (реализующий `ITrackSequencer`) управляет порядком треков и поведением лупинга.

- **Последовательный режим** — треки воспроизводятся в порядке перечисления в `MusicPlaylist.tracks`.
- **Shuffle-режим** — при `MusicPlaylist.shuffle = true` список треков перемешивается **алгоритмом Фишера-Йетса** через `IRandomService` при каждом зацикливании плейлиста. Shuffle повторно применяется в начале каждого цикла — одна и та же последовательность никогда не повторяется в двух соседних циклах.
- **Управление лупом** — при `MusicPlaylist.loop = false` и завершении последнего трека `AutoAdvanceLoop` выходит без планирования нового кросфейда, и музыка останавливается после финального fade-out.

`IsSingleTrack` предоставляется `TrackSequencer` и используется `MusicPlayer` для выбора быстрого пути с нативным лупом.

---

## TrackLoader и кеширование

`TrackPreLoader` (реализующий `ITrackLoader`) обрабатывает асинхронную загрузку ассетов `AudioClip` через Addressables.

```csharp
public async UniTask<AudioClip> LoadAsync(AssetReferenceT<AudioClip> reference, CancellationToken ct)
```

Загруженные клипы кешируются по GUID ассета. Когда `AutoAdvanceLoop` вызывает `PreloadNext()`, следующий клип загружается пока в текущем треке ещё остаётся `crossfadeDuration` секунд — к началу кросфейда клип уже в памяти. `ReleaseAll()` освобождает все загруженные хэндлы за один вызов — вызывается в `MusicPlayer.OnDestroy()` и перед каждым `CrossfadeTo()`.

---

## Fader

`Fader` (реализующий `IFader`) обеспечивает интерполяцию громкости:

```csharp
public async UniTask Fade(AudioSource source, float from, float to, float duration, CancellationToken ct)
```

Громкость лерпируется покадрово через `ITimeService.UnscaledDeltaTime` — фейды не зависят от `Time.timeScale`, паузирование игры не замораживает выполняющийся fade. `CancellationToken` позволяет немедленно прервать любой выполняющийся fade при запуске новой операции.

---

## Звуковые эффекты

### SoundList

`SoundList` — `ZenjexBehaviour`, предоставляющий `ISoundProvider`. Хранит `DictionaryData<SoundType, AudioClipGroup>` — сериализуемый словарь, маппирующий типы звуковых событий на группы аудиоклипов.

```csharp
public AudioClip GetSound(SoundType soundType)
{
    if (soundClips.TryGetValue(soundType, out AudioClipGroup group))
        return group.TryGetRandom(_random);
    return null;
}
```

`AudioClipGroup` — простой массив ссылок `AudioClip`. `TryGetRandom` выбирает один случайно через `IRandomService`, добавляя вариативность повторяющимся звукам: шаги, удары мечом, звуки попаданий. Один `SoundType` может иметь 3–5 вариантов в своей группе для избегания механической повторяемости.

### SoundPlayer

`SoundPlayer` — `ZenjexBehaviour`-компонент, размещаемый рядом с `SoundComponent` на акторе (игроке, враге). Резолвит `ISoundProvider` из соседнего компонента и воспроизводит клипы через типизированные `AudioSource`-слоты:

```csharp
public async UniTask PlaySound(SoundType type, Action onSoundFinished = null)
{
    var sound = _soundProvider.GetSound(type);
    if (sound == null) return;

    if (soundComponent.SoundSources.TryGetValue(type, out AudioSource source))
    {
        source.clip = sound;
        soundComponent.PlaySound(type);
        await UniTask.WaitWhile(() => source.isPlaying, ..., _cancellationToken);
        onSoundFinished?.Invoke();
    }
}
```

`PlaySound` — awaitable-метод: вызывающий код может `await`-ить его чтобы знать точный момент завершения клипа. `_cancellationToken` привязан к `OnDestroy` компонента, поэтому выполняющийся await автоматически отменяется при уничтожении актора во время воспроизведения.

<!-- 📸 Скриншот: компонент SoundList в инспекторе с DictionaryData SoundType → AudioClipGroup -->

---

## SoundService — привязка громкости

`SoundService` (реализующий `ISoundService`) — единственный источник истины для громкостей аудио:

```csharp
public ReactiveProperty<float> SoundVolumeRP { get; set; } = new(1f);
public ReactiveProperty<float> MusicVolumeRP { get; set; } = new(1f);
```

`MusicPlayer` подписывается на `MusicVolumeRP` в `Awake` и реактивно обновляет `_targetVolume` — без поллинга, без вызовов Update. SFX `AudioSource`-ы подписываются на `SoundVolumeRP` через `SoundComponent`. UI настроек просто пишет в эти свойства; все обновления аудио propagate автоматически.

Значения громкости персистируются в `SystemSettings` (отдельный от `GameProgress` объект сохранения):

```csharp
public void ReadSettings(SystemSettings s)    { SoundVolumeRP.Value = s.SoundVolume; MusicVolumeRP.Value = s.MusicVolume; }
public void WriteToSettings(SystemSettings s) { s.SoundVolume = SoundVolumeRP.CurrentValue; s.MusicVolume = MusicVolumeRP.CurrentValue; }
```

`SaveLoadService` всегда записывает `SystemSettings` при сохранении, независимо от `isInitial` — настройки громкости переживают старты новых игр.

---

## MenuButtonSound

`MenuButtonSound` добавляет аудио-обратную связь при наведении и клике на кнопки главного меню без создания подкласса или дополнительной настройки — это самодостаточный `MonoBehaviour`, добавляемый рядом с компонентом `Button`.

```csharp
public void OnPointerEnter(PointerEventData eventData)
{
    if (!button.interactable) return;
    PlayHoverSound().Forget();
}
```

Булевые защиты `_wasHovered` и `_wasPressed` предотвращают стакинг звуков: если hover/click-звук уже воспроизводится (первый `await` ещё не вернул управление), повторный вызов немедленно возвращает управление. Это корректно обрабатывает быстрые движения мыши или двойные клики без покадрового отслеживания.

Observable `OnClickSoundFinished` (`Subject<Unit>`) предоставляется для случаев когда вызывающему коду нужно задержать переход сцены до завершения звука клика — например, не загружать следующую сцену пока не доиграет звук нажатия кнопки меню.
