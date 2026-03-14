[🇬🇧 English](Custom-Libraries-EN) &nbsp;|&nbsp; [🇷🇺 Русский](Custom-Libraries-RU)

# Собственные библиотеки и расширения

## Содержание
- [FastMath](#fastmath)
- [Сериализуемые векторные типы](#сериализуемые-векторные-типы)
- [Сериализуемые коллекции](#сериализуемые-коллекции)
- [UniTask Extensions](#unitask-extensions)
- [Functional Extensions](#functional-extensions)
- [Array Extensions](#array-extensions)
- [GameLogger](#gamelogger)
- [DrawDebugRuntime](#drawdebugruntime)
- [FilteredEnumAttribute](#filteredenumattribute)

---

## FastMath

`FastMath` — самодостаточная математическая утилитная библиотека в `Code.Common.FastMath`. Предоставляет два бэкенда в зависимости от контекста: managed C#-реализацию для общего использования и Burst-компилируемую для горячих путей.

### FMath — managed-бэкенд

`FMath` — `static partial class`, реализующий классические fast-math алгоритмы:

#### Fast Inverse Square Root

Алгоритм быстрого обратного квадратного корня из Quake III Arena, включённый целиком с оригинальной магической константой:

```csharp
public static float FastInvSqrt(float x, bool prescise = false)
{
    const int MAGIC_NUMBER = 0x5f3759df;
    float xhalf = 0.5f * x;
    int i = FloatToInt32Bits(x);        // хакерские манипуляции с битами float
    i = MAGIC_NUMBER - (i >> 1);        // первый магический шаг
    x = Int32BitsToFloat(i);
    x = x * (1.5f - xhalf * x * x);    // одна итерация Ньютона-Рафсона

    if (prescise)
        x = x * (1.5f - xhalf * x * x); // опциональная вторая итерация

    return x;
}
```

Битовая интерпретация использует unsafe pointer casts во избежание аллокации `BitConverter`:

```csharp
private static unsafe int FloatToInt32Bits(float value) => *(int*)&value;
private static unsafe float Int32BitsToFloat(int value)  => *(float*)&value;
```

#### Дополнительные методы

| Метод | Описание |
|---|---|
| `FastSqrt(float x)` | `x * FastInvSqrt(x)` — быстрее `Mathf.Sqrt` для приближённых вычислений |
| `FastNormalize(ref float x, ref float y, ref float z)` | Нормализация вектора in-place через `FastInvSqrt` |
| `FastLength(float x, float y, float z)` | Длина вектора через `FastInvSqrt` |
| `FastDistance(...)` | Расстояние между двумя точками через `FastLength` |
| `DistanceSquared(...)` | Квадрат расстояния — без квадратного корня; для сравнений `if (dist < r)` |
| `Clamp(float, float, float)` | Ветвебезветвенный зажим float |

**`DistanceSquared` — рекомендуемый выбор для проверок близости** — квадратный корень не нужен при сравнении с порогом в квадрате, и это самая быстрая проверка расстояния.

### BurstMath — Burst-бэкенд

`BurstMath` — `[BurstCompile]`-класс, оборачивающий интринсики `Unity.Mathematics`. Все методы используют `[MethodImpl(MethodImplOptions.AggressiveInlining)]`:

```csharp
[BurstCompile]
public static class BurstMath
{
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public static float BurstInvSqrt(float x)                    => math.rsqrt(x);
    public static float BurstSqrt(float x)                       => math.sqrt(x);
    public static float BurstDistanceSquared(float3 a, float3 b) => math.dot(b - a, b - a);
    public static float BurstDistance(float3 a, float3 b)        => math.distance(a, b);
    public static float3 BurstNormalize(float3 v)                => math.normalize(v);
}
```

`BurstMath` используется в системах, работающих внутри Burst-джобов (NavMesh-запросы, проверки физического перекрытия). `FMath` используется в обычной C#-игровой логике, где Burst недоступен.

### FastMathExtensions

Методы расширения на `Vector3` и `float3`, оборачивающие вызовы `FMath` для эргоничного использования:

```csharp
public static float FastMagnitude(this Vector3 v)    => FMath.FastLength(v.x, v.y, v.z);
public static Vector3 FastNormalized(this Vector3 v) => ...;
public static float SqrDistanceTo(this Vector3 a, Vector3 b) => FMath.DistanceSquared(...);
```

<!-- 📸 Скриншот: результаты перфоманс-тестов FastMath vs Mathf.Sqrt в Unity Test Runner -->

---

## Сериализуемые векторные типы

`Vector3`, `Quaternion` и `Transform` от Unity не JSON-сериализуемы по умолчанию. Проект определяет кастомные сериализуемые аналоги, используемые повсеместно в системе сохранений и статических данных.

### Vector3Data

```csharp
[Serializable]
public class Vector3Data
{
    public float X, Y, Z;
}
```

Поставляется с `PropertyDrawer`, рендерящим его идентично нативному полю Unity `Vector3` — `x`, `y`, `z` на одной строке. Методы расширения: `ToVector3()`, `ToVector3Data()`, `ToFloat3()`.

### QuatData

```csharp
[Serializable]
public class QuatData
{
    public float X, Y, Z, W;
}
```

`QuatComplex` предоставляет операции с комплексными числами для эффективного slerp без инстанцирования `Quaternion`. Методы расширения: `ToQuaternion()`, `ToQuatData()`.

### TransformData

Объединяет `Vector3Data Position`, `QuatData Rotation` и `Vector3Data Scale`. Используется для `PlayerWorldData` и любого персистированного трансформа `GameObject`. `PropertyDrawer` сворачивается в одну строку инспектора или разворачивается для показа всех трёх подполей.

### Coordinates

Как `TransformData`, но без масштаба — используется для позиций точек спауна в `LevelStaticData` и позиций лута в `SoulsCollected`. Имеет `PropertyDrawer` с кнопкой "Copy from Scene Object", читающей трансформ выбранного объекта в SceneView и заполняющей поля.

### Расширения конвертации

`UnityConversionExtensions` предоставляет полную поверхность конвертации:

```csharp
TransformData   ToTransformData(this Transform t)
Coordinates     ToCoordinates(this Transform t)
TransformData   ToTransformData(this TransformData d)  // копирование
void            ApplyTo(this TransformData d, Transform t)
```

---

## Сериализуемые коллекции

Подробно рассмотрены в [Система сохранений — Сериализуемые коллекции](Save-System-RU#сериализуемые-коллекции).

Кратко: `DictionaryData<TKey, TValue>` и `HashSetData<T>` расширяют свои BCL-аналоги и реализуют `ISerializationCallbackReceiver` для поддержания сериализуемых backing-листов. Оба поставляются с реализациями `PropertyDrawer`. `DictionaryData` дополнительно предоставляет `ForceSerialization()` для редакторного кода.

---

## UniTask Extensions

Находится в `Code.Common.Extensions.UniTaskExtensions`.

Оператор `await` в C# не может напрямую применяться к `null`-выражению. Это расширение добавляет overload-ы `GetAwaiter()` для нуллабельных UniTask-типов:

```csharp
public static UniTask.Awaiter GetAwaiter(this UniTask? task)
    => (task ?? UniTask.CompletedTask).GetAwaiter();

public static UniTask<T>.Awaiter GetAwaiter<T>(this UniTask<T>? task)
    => (task ?? UniTask.FromResult(default(T))).GetAwaiter();
```

Это позволяет использовать null-conditional оператор с async-методами:

```csharp
// Без расширения — не компилируется:
await _service?.LoadAsync();

// С расширением — компилируется и выполняется безопасно:
await _service?.LoadAsync();           // UniTask?  → завершается мгновенно если null
var result = await _repo?.GetAsync();  // UniTask<T>? → возвращает default(T) если null
```

Используется повсюду в слое фабрики и сервисов там, где опциональные сервисы могут отсутствовать в некоторых конфигурациях.

---

## Functional Extensions

Находится в `Code.Common.Extensions.FunctionalExtensions`.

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

Позволяет fluent builder-стиль инициализации без создания отдельного builder-класса:

```csharp
// Цепочка нескольких вызовов настройки на созданном объекте:
var config = new EnemyConfig()
    .With(c => c.MaxHealth = 100f)
    .With(c => c.AttackDamage = 15f)
    .With(c => c.IsElite = true, when: isElite);

// Полезно для настройки MonoBehaviour в методах фабрики:
var go = new GameObject("Enemy")
    .With(g => g.layer = enemyLayer)
    .With(g => g.tag = "Enemy");
```

Условный overload (`when: bool`) избегает `if`-выражений внутри цепочек, сохраняя код фабрики линейным и читаемым.

---

## Array Extensions

Находится в `Code.Common.Extensions.ArrayExtensions`.

```csharp
public static void Empty<T>(this T[] array) where T : class
{
    if (array == null) return;
    Array.Clear(array, 0, array.Length);
}
```

Null-safe обёртка `Array.Clear` для массивов ссылочных типов. Устанавливает все элементы в `null` без аллокации нового массива. Используется когда пулированный массив нужно очистить перед возвратом в пул.

---

## GameLogger

Находится в `Code.Common.Logging.GameLogger`.

`GameLogger` (реализующий `IGameLog`) добавляет автоматическую информацию о вызывающем коде к каждому сообщению через рефлексию `StackFrame`:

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

**Всё тело метода находится внутри compile-time условия** — в `Shipping`-сборках (где не определены ни `DEVELOPMENT_BUILD`, ни `UNITY_EDITOR`) метод компилируется в ничто. Нулевые накладные расходы в продакшне.

Overload `LogValue<TProperty, TValue>` предназначен для логирования изменений свойств:

```csharp
_logger.LogValue(_speed, newSpeed);
// Вывод: "Log [PlayerMove.SetSpeed] Set _speed to 12.5"
```

`IGameLog` инжектируется через DI, поэтому тесты могут подставлять мок, захватывающий вызовы логирования для assertion без записи в консоль Unity.

---

## DrawDebugRuntime

Находится в `Code.Common.DebugUtils.DrawDebugRuntime`.

Утилита для рисования отладочных фигур в рантайме (не только в редакторе). Предоставляет `DrawSphere`, `DrawWireCube`, `DrawLine`, `DrawRay` — все реализованы через `GL` immediate mode, поэтому рендерятся как в Editor Play Mode, так и в development-сборках.

Все методы обёрнуты в `#if DEVELOPMENT_BUILD || UNITY_EDITOR` и компилируются в ничто в Shipping-сборках — паттерн аналогичен GameLogger.

---

## FilteredEnumAttribute

Находится в `Code.Common.Attributes.FilteredEnumAttribute`.

Кастомный `PropertyAttribute`, удаляющий конкретные значения из enum-дропдауна в инспекторе:

```csharp
[FilteredEnum(DebugConfiguration.None)]
public DebugConfiguration DebugConfiguration = DebugConfiguration.Development;
```

Сопутствующий `FilteredEnumDrawer` (`PropertyDrawer`) строит отфильтрованный массив `GUIContent[]`, исключающий указанное значение из popup. Это предотвращает случайное оставление конфига в состоянии сентинела `None`, обычно означающем "не сконфигурировано".

Используется на `GameBuildData.DebugConfiguration` и `GameBuildData.TargetPlatform`.
