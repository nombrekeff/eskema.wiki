# Date Validators

Temporal predicates for `DateTime` values. Combine with `toDateTime` to parse strings first.

---

## Core

| Validator                                                          | Meaning                                           |
| ------------------------------------------------------------------ | ------------------------------------------------- |
| `isDateBefore(dt, inclusive:false)`                                | Value is strictly before (or equal if inclusive). |
| `isDateAfter(dt, inclusive:false)`                                 | Value is strictly after (or equal if inclusive).  |
| `isDateBetween(start,end, inclusiveStart:true, inclusiveEnd:true)` | Value lies within interval.                       |
| `isDateSameDay(dt)`                                                | Same calendar day.                                |
| `isDateInPast(allowNow:true)`                                      | In past (or now).                                 |
| `isDateInFuture(allowNow:true)`                                    | In future (or now).                               |

## Composition

```dart
final pastEvent = toDateTime(isDateInPast());
final futureWindow = toDateTime(isDateBetween(DateTime.now(), DateTime.now().add(Duration(days:30))));
```

## Builder Equivalents

After coercion: `.toDateTime().after(dt)`, `.betweenDates(start,end)`, `.sameDay(dt)`, `.inPast()`, `.inFuture()`.

## Edge Cases

- All comparisons use UTC semantics of the underlying `DateTime` instances; ensure consistent time zones.
- `isDateBetween` asserts `end >= start`.

## Example

```dart
final subscription = eskema({
	'started': toDateTime(isDateInPast()),
	'renews': toDateTime(isDateInFuture()),
});
```

## Where Next

- [Transformers](./Transformers.md)
- [Comparison Validators](./Comparison-Validators.md)
- [Validators Overview](./Validators.md)
