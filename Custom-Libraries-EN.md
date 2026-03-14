[🇬🇧 English](Custom-Libraries-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Custom-Libraries-RU)

# Custom Libraries & Extensions

## Table of Contents
- [FastMath](#fastmath)
- [Serialisable Vector Types](#serialisable-vector-types)
- [Serialisable Collections](#serialisable-collections)
- [UniTask Extensions](#unitask-extensions)
- [Functional Extensions](#functional-extensions)
- [Array Extensions](#array-extensions)
- [GameLogger](#gamelogger)
- [DrawDebugRuntime](#drawdebugruntime)
- [FilteredEnumAttribute](#filteredenumattribute)

---

## FastMath

`FastMath` is a standalone math utility library in `Code.Common.FastMath`. It provides two backends depending on context: a managed C# implementation for general use and a Burst-compiled implementation for hot paths.

### FMath — managed backend

`FMath` is a `static partial class` that implements classic fast-math algorithms:

#### Fast Inverse Square Root

The Quake III Arena fast inverse square root algorithm, included in full with the original magic constant:

```csharp
public static float FastInvSqrt(float x, bool prescise = false)
{
    const int MAGIC_NUMBER = 0x5f3759df;
    float xhalf = 0.5f * x;
    int i = FloatToInt32Bits(x);        // evil floating point bit-level hack
    i = MAGIC_NUMBER - (i >> 1);        // first magic step
    x = Int32BitsToFloat(i);
    x = x * (1.5f - xhalf * x * x);    // one Newton-Raphson iteration

    if (prescise)
        x = x * (1.5f - xhalf * x * x); // optional second iteration

    return x;
}
```

The bit reinterpretation uses unsafe pointer casts to avoid `BitConverter` allocation:

```csharp
private static unsafe int FloatToInt32Bits(float value) => *(int*)&value;
private static unsafe float Int32BitsToFloat(int value)  => *(float*)&value;
```

#### Additional methods

| Method | Description |
|---|---|
| `FastSqrt(float x)` | `x * FastInvSqrt(x)` — faster than `Mathf.Sqrt` for approximate use |
| `FastNormalize(ref float x, ref float y, ref float z)` | In-place vector normalisation using `FastInvSqrt` |
| `FastLength(float x, float y, float z)` | Vector length via `FastInvSqrt` |
| `FastDistance(...)` | Distance between two points using `FastLength` |
| `DistanceSquared(...)` | Squared distance — no square root at all; use for `if (dist < r)` comparisons |
| `Clamp(float, float, float)` | Branchless float clamp |

**`DistanceSquared` is the recommended choice for proximity checks** — no square root is needed when comparing against a squared threshold, and it is the fastest possible distance test.

### BurstMath — Burst backend

`BurstMath` is a `[BurstCompile]` static class that wraps `Unity.Mathematics` intrinsics. All methods use `[MethodImpl(MethodImplOptions.AggressiveInlining)]`:

```csharp
[BurstCompile]
public static class BurstMath
{
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public static float BurstInvSqrt(float x)               => math.rsqrt(x);
    public static float BurstSqrt(float x)                  => math.sqrt(x);
    public static float BurstDistanceSquared(float3 a, float3 b) => math.dot(b - a, b - a);
    public static float BurstDistance(float3 a, float3 b)   => math.distance(a, b);
    public static float3 BurstNormalize(float3 v)           => math.normalize(v);
}
```

`BurstMath` is used in systems that run inside Burst jobs (NavMesh queries, physics overlap checks). `FMath` is used in regular C# game logic where Burst is not available.

### FastMathExtensions

Extension methods on `Vector3` and `float3` that wrap `FMath` calls for ergonomic use:

```csharp
public static float FastMagnitude(this Vector3 v)   => FMath.FastLength(v.x, v.y, v.z);
public static Vector3 FastNormalized(this Vector3 v) => ...;
public static float SqrDistanceTo(this Vector3 a, Vector3 b) => FMath.DistanceSquared(...);
```

<!-- 📸 Screenshot: Performance test results comparing FastMath vs Mathf.Sqrt in Unity Test Runner -->

---

## Serialisable Vector Types

Unity's `Vector3`, `Quaternion`, and `Transform` are not JSON-serialisable by default. The project defines custom serialisable counterparts used throughout the save system and static data.

### Vector3Data

```csharp
[Serializable]
public class Vector3Data
{
    public float X, Y, Z;
}
```

Comes with a `PropertyDrawer` that renders it identically to Unity's native `Vector3` field — `x`, `y`, `z` on one line. Extension methods: `ToVector3()`, `ToVector3Data()`, `ToFloat3()`.

### QuatData

```csharp
[Serializable]
public class QuatData
{
    public float X, Y, Z, W;
}
```

`QuatComplex` provides complex number operations used for efficient slerp without instantiating `Quaternion`. Extension methods: `ToQuaternion()`, `ToQuatData()`.

### TransformData

Combines `Vector3Data Position`, `QuatData Rotation`, and `Vector3Data Scale`. Used for `PlayerWorldData` and any persisted `GameObject` transform. The `PropertyDrawer` folds into a single inspector row or expands to show all three sub-fields.

### Coordinates

Like `TransformData` but without scale — used for spawn point positions in `LevelStaticData` and loot positions in `SoulsCollected`. Has a `PropertyDrawer` with a "Copy from Scene Object" button that reads the selected object's transform in the SceneView and fills the fields.

### Conversion extensions

`UnityConversionExtensions` provides the full conversion surface:

```csharp
TransformData   ToTransformData(this Transform t)
Coordinates     ToCoordinates(this Transform t)
TransformData   ToTransformData(this TransformData d)  // copy
void            ApplyTo(this TransformData d, Transform t)
```

---

## Serialisable Collections

Covered in depth in [Save System — Serialisable Collections](Save-System-EN#serialisable-collections).

Summary: `DictionaryData<TKey, TValue>` and `HashSetData<T>` extend their BCL counterparts and implement `ISerializationCallbackReceiver` to maintain serialisable backing lists. Both ship with `PropertyDrawer` implementations. `DictionaryData` additionally exposes `ForceSerialization()` for Editor-side code.

---

## UniTask Extensions

Located in `Code.Common.Extensions.UniTaskExtensions`.

The C# `await` operator cannot be applied to a `null` expression directly. This extension adds `GetAwaiter()` overloads for nullable UniTask types:

```csharp
public static UniTask.Awaiter GetAwaiter(this UniTask? task)
    => (task ?? UniTask.CompletedTask).GetAwaiter();

public static UniTask<T>.Awaiter GetAwaiter<T>(this UniTask<T>? task)
    => (task ?? UniTask.FromResult(default(T))).GetAwaiter();
```

This enables the null-conditional operator with async methods:

```csharp
// Without the extension — won't compile:
await _service?.LoadAsync();

// With the extension — compiles and runs safely:
await _service?.LoadAsync();          // UniTask?  → completes immediately if null
var result = await _repo?.GetAsync(); // UniTask<T>? → returns default(T) if null
```

Used throughout the factory and service layer wherever optional services may not be present in all configurations.

---

## Functional Extensions

Located in `Code.Common.Extensions.FunctionalExtensions`.

```csharp
public static T With<T>(this T self, Action<T> set)
{
    set.Invoke(self);
    return self;
}

public static T With<T>(this T self, Action<T> apply, bool when)
{
    if (when)
        apply?.Invoke(self);
    return self;
}
```

Enables fluent builder-style initialisation without requiring a dedicated builder class:

```csharp
// Chain multiple setup calls on a newly created object:
var config = new EnemyConfig()
    .With(c => c.MaxHealth = 100f)
    .With(c => c.AttackDamage = 15f)
    .With(c => c.IsElite = true, when: isElite);

// Useful for MonoBehaviour setup in factory methods:
var go = new GameObject("Enemy")
    .With(g => g.layer = enemyLayer)
    .With(g => g.tag = "Enemy");
```

The conditional overload (`when: bool`) avoids `if` statements inside chains, keeping factory code linear and readable.

---

## Array Extensions

Located in `Code.Common.Extensions.ArrayExtensions`.

```csharp
public static void Empty<T>(this T[] array) where T : class
{
    if (array == null) return;
    Array.Clear(array, 0, array.Length);
}
```

A null-safe `Array.Clear` wrapper for reference-type arrays. Sets all elements to `null` without allocating a new array. Used when a pooled array needs to be cleared before returning to the pool.

---

## GameLogger

Located in `Code.Common.Logging.GameLogger`.

`GameLogger` (implementing `IGameLog`) adds automatic caller information to every log message using `StackFrame` reflection:

```csharp
public void Log(string message)
{
#if DEVELOPMENT_BUILD || UNITY_EDITOR
    StackFrame frame = new(1);
    MethodBase callingMethod = frame.GetMethod();
    Type callerType = callingMethod?.DeclaringType;

    ULog.Log($"Log [{callerType.Name}.{callingMethod.Name}] {message}");
#endif
}
```

**The entire method body is inside a compile-time conditional** — in `Shipping` builds (where neither `DEVELOPMENT_BUILD` nor `UNITY_EDITOR` is defined), the method compiles to nothing. Zero runtime overhead in production.

The `LogValue<TProperty, TValue>` overload is designed for property change logging:

```csharp
_logger.LogValue(_speed, newSpeed);
// Output: "Log [PlayerMove.SetSpeed] Set _speed to 12.5"
```

`IGameLog` is injected via DI, so tests can supply a mock that captures log calls for assertion without writing to the Unity console.

---

## DrawDebugRuntime

Located in `Code.Common.DebugUtils.DrawDebugRuntime`.

A utility for drawing debug shapes at runtime (not just in the Editor). Provides `DrawSphere`, `DrawWireCube`, `DrawLine`, `DrawRay` — all implemented via `GL` immediate mode so they render in both Editor Play Mode and development builds.

All methods are wrapped in `#if DEVELOPMENT_BUILD || UNITY_EDITOR` guards and compile to nothing in Shipping builds, matching the GameLogger pattern.

---

## FilteredEnumAttribute

Located in `Code.Common.Attributes.FilteredEnumAttribute`.

A custom `PropertyAttribute` that removes specific values from an enum dropdown in the Inspector:

```csharp
[FilteredEnum(DebugConfiguration.None)]
public DebugConfiguration DebugConfiguration = DebugConfiguration.Development;
```

The companion `FilteredEnumDrawer` (`PropertyDrawer`) builds a filtered `GUIContent[]` array that excludes the specified value from the popup. This prevents developers from accidentally leaving a config in the `None` sentinel state, which typically means "not configured".

Used on `GameBuildData.DebugConfiguration` and `GameBuildData.TargetPlatform`.
