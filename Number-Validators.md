# Number Validators

Range and comparison helpers for numeric constraints. All operate on numeric types (`int` / `double`). Coerce first with `toInt`, `toDouble`, or `toNum` if inputs may be strings.

---

## Core

| Validator            | Meaning         |
| -------------------- | --------------- |
| `isLt(max)`          | `< max`         |
| `isLte(max)`         | `<= max`        |
| `isGt(min)`          | `> min`         |
| `isGte(min)`         | `>= min`        |
| `isInRange(min,max)` | Inclusive range |

## Composition

```dart
final percent = toInt(isInRange(0, 100));
```

## Combining With Other Validators

```dart
final positiveQty = toInt(isGte(1));
final prices = listEach(toDouble(isGte(0.0)));
```

## Builder Equivalents

| Predicate        | Builder         |
| ---------------- | --------------- |
| `isGt(n)`        | `.gt(n)`        |
| `isGte(n)`       | `.gte(n)`       |
| `isLt(n)`        | `.lt(n)`        |
| `isLte(n)`       | `.lte(n)`       |
| `isInRange(a,b)` | `.between(a,b)` |

## Edge Cases

- `NaN` is excluded via internal asserts (assert numeric arguments sane).
- Use `toIntStrict` for rejecting `12.0` as int.
- Use safe variant: `toIntSafe` for 53‑bit integer boundaries.

## Example

```dart
final order = eskema({
	'qty': toInt(isInRange(1, 999)),
	'price': toDouble(isGte(0)),
});
```

## Where Next

- [Comparison Validators](./Comparison-Validators.md)
- [Transformers](./Transformers.md)
- [Validators Overview](./Validators.md)
