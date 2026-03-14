[🇬🇧 English](Audio-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Audio-RU)

# Audio System

## Table of Contents
- [Overview](#overview)
- [MusicPlayer](#musicplayer)
- [Track Sequencer & Shuffle](#track-sequencer--shuffle)
- [Track Loader & Caching](#track-loader--caching)
- [Fader](#fader)
- [Sound Effects](#sound-effects)
- [SoundService — volume binding](#soundservice--volume-binding)
- [MenuButtonSound](#menubuttonsound)

---

## Overview

The audio system has two independent subsystems:

- **Music** — a fully async multi-track player with crossfade, shuffle, and per-level playlist support.
- **SFX** — a component-level sound list mapped to randomised audio clip groups.

Both subsystems read their volume from `ISoundService` reactive properties, so a single settings slider updates all active audio in real time.

---

## MusicPlayer

`MusicPlayer` is a `ZenjexBehaviour` that manages background music. It operates on two `AudioSource` slots — `activeSource` and `stagingSource` — that swap roles after every crossfade.

### Three performance paths

The player automatically selects one of three paths based on the loaded playlist:

| Playlist state | Path | What happens |
|---|---|---|
| Empty / null | No-op | All public methods return immediately; nothing is loaded |
| Single track | Native loop | `AudioSource.loop = true`; crossfade and auto-advance are bypassed |
| Multiple tracks | Crossfade loop | Next clip pre-loaded via Addressables; auto-advance with crossfade |

The single-track optimisation is important for level music that uses one long ambient track — it delegates looping to the engine with zero per-frame overhead.

### Play / Stop / CrossfadeTo

```csharp
public async UniTask Play()           // fade in from silence
public async UniTask Stop()           // fade out to silence
public async UniTask CrossfadeTo(MusicPlaylist playlist)  // crossfade to new playlist
```

All three are `async UniTask` methods. Each call to `Play()` or `CrossfadeTo()` starts a new `CancellationTokenSource` session — any in-flight coroutine (fade, crossfade) is cancelled before the new one begins, preventing overlapping async operations.

### Auto-advance loop

For multi-track playlists, after `Play()` completes its fade-in, `AutoAdvanceLoop` runs as a background `UniTask`. It monitors `activeSource.time` and — when the remaining playback time equals `crossfadeDuration` — triggers a crossfade to the next track. During the crossfade, the next track is loaded into `stagingSource`, its volume fades up from 0 to target while `activeSource` fades down. When the crossfade completes, the sources swap (`activeSource ↔ stagingSource`), and the next track is pre-loaded immediately for the following cycle.

### Configuration

`MusicPlayerConfig` ScriptableObject drives all timing:

| Field | Default | Purpose |
|---|---|---|
| `fadeInDuration` | 1.5 s | Time for volume to rise from 0 to target on `Play()` |
| `fadeOutDuration` | 1.5 s | Time for volume to fall to 0 on `Stop()` |
| `crossfadeDuration` | 2 s | Overlap duration between outgoing and incoming tracks |

<!-- 📸 Screenshot: MusicPlayer component in inspector showing both AudioSources -->

---

## Track Sequencer & Shuffle

`TrackSequencer` (implementing `ITrackSequencer`) manages track ordering and looping behaviour.

- **Sequential mode** — tracks play in the order they are listed in `MusicPlaylist.tracks`.
- **Shuffle mode** — when `MusicPlaylist.shuffle = true`, the track list is shuffled using the **Fisher-Yates algorithm** via `IRandomService` each time the playlist loops. The shuffle is re-applied at the start of every loop cycle, so the same sequence never repeats across two consecutive loops.
- **Loop control** — when `MusicPlaylist.loop = false` and the last track ends, `AutoAdvanceLoop` exits without scheduling a new crossfade, and the music stops after the final fade-out.

`IsSingleTrack` is exposed by `TrackSequencer` and used by `MusicPlayer` to select the native-loop fast path.

---

## Track Loader & Caching

`TrackPreLoader` (implementing `ITrackLoader`) handles async loading of `AudioClip` assets from Addressables.

```csharp
public async UniTask<AudioClip> LoadAsync(AssetReferenceT<AudioClip> reference, CancellationToken ct)
```

Loaded clips are cached by asset GUID. When `AutoAdvanceLoop` calls `PreloadNext()`, the next clip is fetched while the current track still has `crossfadeDuration` seconds remaining — by the time the crossfade begins, the clip is already in memory. `ReleaseAll()` releases every loaded handle in one call, called on `MusicPlayer.OnDestroy()` and before each `CrossfadeTo()`.

---

## Fader

`Fader` (implementing `IFader`) provides volume interpolation:

```csharp
public async UniTask Fade(AudioSource source, float from, float to, float duration, CancellationToken ct)
```

Volume is lerped frame-by-frame using `ITimeService.UnscaledDeltaTime`, so fades are not affected by `Time.timeScale` — pausing the game does not freeze a running fade. The `CancellationToken` allows any in-progress fade to be aborted immediately when a new operation starts.

---

## Sound Effects

### SoundList

`SoundList` is a `ZenjexBehaviour` that provides `ISoundProvider`. It holds a `DictionaryData<SoundType, AudioClipGroup>` — a serialisable dictionary mapping sound event types to groups of audio clips.

```csharp
public AudioClip GetSound(SoundType soundType)
{
    if (soundClips.TryGetValue(soundType, out AudioClipGroup group))
        return group.TryGetRandom(_random);
    return null;
}
```

`AudioClipGroup` is a simple array of `AudioClip` references. `TryGetRandom` picks one at random using `IRandomService`, giving variance to repeated sounds: footsteps, sword swings, impact hits. The same `SoundType` can have 3–5 variants in its group to avoid mechanical repetition.

### SoundPlayer

`SoundPlayer` is a `ZenjexBehaviour` component placed alongside a `SoundComponent` on an actor (player, enemy). It resolves `ISoundProvider` from the sibling component and plays clips through typed `AudioSource` slots:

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

`PlaySound` is awaitable — the caller can `await` it to know exactly when the clip finishes. The `_cancellationToken` is bound to the component's `OnDestroy`, so an in-progress await is automatically cancelled if the actor is destroyed mid-play.

<!-- 📸 Screenshot: SoundList component in inspector showing DictionaryData of SoundType → AudioClipGroup -->

---

## SoundService — volume binding

`SoundService` (implementing `ISoundService`) is the single source of truth for audio volumes:

```csharp
public ReactiveProperty<float> SoundVolumeRP { get; set; } = new(1f);
public ReactiveProperty<float> MusicVolumeRP { get; set; } = new(1f);
```

`MusicPlayer` subscribes to `MusicVolumeRP` on `Awake` and updates `_targetVolume` reactively — no polling, no Update calls. SFX `AudioSource`s subscribe to `SoundVolumeRP` through the `SoundComponent`. The settings UI simply writes to these properties; all audio updates propagate automatically.

Volume values are persisted in `SystemSettings` (a separate save object from `GameProgress`):

```csharp
public void ReadSettings(SystemSettings s)  { SoundVolumeRP.Value = s.SoundVolume; MusicVolumeRP.Value = s.MusicVolume; }
public void WriteToSettings(SystemSettings s) { s.SoundVolume = SoundVolumeRP.CurrentValue; s.MusicVolume = MusicVolumeRP.CurrentValue; }
```

`SaveLoadService` always writes `SystemSettings` on save, regardless of `isInitial` — volume preferences survive new game starts.

---

## MenuButtonSound

`MenuButtonSound` adds hover and click audio feedback to main menu buttons without requiring a subclass or additional setup — it is a standalone `MonoBehaviour` that is added alongside a `Button` component.

```csharp
public void OnPointerEnter(PointerEventData eventData)
{
    if (!button.interactable) return;
    PlayHoverSound().Forget();
}
```

A `_wasHovered` and `_wasPressed` bool guard prevents sound stacking: if hover/click sound is already playing (the first `await` has not returned), a second call returns immediately. This handles rapid mouse movement or double-clicks gracefully without per-frame tracking.

The `OnClickSoundFinished` observable (`Subject<Unit>`) is exposed for cases where the caller needs to delay a scene transition until the click sound has completed — for example, not loading the next scene until the menu button click sound plays out.
