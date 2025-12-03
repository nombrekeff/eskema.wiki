# Type Validators

Primitive type guards ensure downstream validators operate on expected shapes. Prefer cached constants (e.g. `$isString`) for zero‑arg performance and readability.

---

## Core Functions

| Validator         | Accepts    | Purpose              | Notes                      |
| ----------------- | ---------- | -------------------- | -------------------------- |
| `isString()`      | `String`   | Narrow type          | `$isString` cached         |
| `isInt()`         | `int`      | Narrow integer type  | `$isInt`                   |
| `isDouble()`      | `double`   | Narrow floating type | `$isDouble`                |
| `isNumber()`      | `num`      | Int or double        | `$isNumber`                |
| `isBool()`        | `bool`     | Boolean type         | `$isBool`                  |
| `isList<T>()`     | `List`     | Generic list         | `$isList` (erased generic) |
| `isMap<K,V>()`    | `Map`      | Generic map          | `$isMap`                   |
| `isSet<T>()`      | `Set`      | Set collection       | `$isSet`                   |
| `isDateTime()`    | `DateTime` | DateTime instance    | `$isDateTime`              |
| `isFunction()`    | `Function` | Function objects     | `$isFunction`              |
| `isIterable<T>()` | `Iterable` | Any iterable         | `$isIterable`              |
| `isRecord()`      | `Record`   | Dart record          | —                          |
| `isSymbol()`      | `Symbol`   | Symbol               | `$isSymbol`                |
| `isEnum()`        | `Enum`     | Enum                 | `$isEnum`                  |
| `isFuture<T>()`   | `Future`   | Future of T          | `$isFuture`                |

All are built via generic `isType<T>()`.

## Nullable / Optional Variants

Wrap with `nullable(...)` or `optional(...)` rather than creating custom variants:

```dart
final maybeString = nullable($isString);     // must exist in map, may be null
final optionalInt = optional($isInt);        // may be missing, if present must be int
```

## Combining With Transformers

Often you coerce first then apply a stricter predicate chain:

```dart
final positiveInt = toInt(isGte(1));
```

## Builder Equivalents

| Type     | Builder Entry                                           | Example                                  |
| -------- | ------------------------------------------------------- | ---------------------------------------- |
| String   | `v().string()`                                          | `v().string().trim().not.empty()`        |
| Int      | `v().int_()` or coercion `.string().toInt()`            | `v().int_().gte(0)`                      |
| Number   | `v().number()` (if available) or coercion `.toDouble()` | `v().toDouble().lte(99.9)`               |
| Bool     | `v().bool()` or coercion `.toBool()`                    | `v().toBool().isTrue()`                  |
| List     | `v().list()`                                            | `.list().each($isNonEmptyString)`        |
| Map      | `v().map()`                                             | `.map().schema({...})`                   |
| DateTime | `v().dateTime()` after coercion `.toDateTime()`         | `.string().toDateTime().after(someDate)` |

## Example

```dart
final payload = eskema({
	'id': $isNonEmptyString,
	'tags': optional($isList & listEach($isNonEmptyString)),
	'meta': optional($isMap),
});
```

## Where Next

- [String Validators](./String-Validators)
- [Number Validators](./Number-Validators)
- [JSON Validators](./JSON-Validators)
- [Validators Overview](./Validators)
