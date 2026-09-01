# Comparison Validators

Generic equality / membership / containment helpers plus length and collection comparisons. Layer with type validators for precision.

---

## Equality

| Validator | Purpose |
|-----------|---------|
| `isEq(value)` | Shallow equality (`==`). | `=` |
| `isDeepEq(collection)` | Deep collection equality (lists/maps/sets). | `==` |

> [!TIP]
> **Compact Syntax**: In `esk` strings, comparison operators like `>`, `<`, `=`, `>=`, `<=`, `<>`, `~`, and `in` can omit parentheses for single values.
> Example: `>18` is equivalent to `>(18)`.

## Membership & Containment

| Validator | Purpose |
|-----------|---------|
| `isOneOf([...])` | Value is one of list elements. |
| `contains(x)` | Container/string contains `x`. |

## Length

Use `length([...])` (generic), `stringLength([...])`, `listLength([...])` for length-based constraints. Provide inner numeric validators (e.g. `isGte(3)`).

## Composition Examples

```dart
final status = isOneOf(['draft','live','archived']);
final idPair = eskemaList([$isString, $isInt]);
final nonEmptyList = $isList & length([isGte(1)]);
```

## Negation

Wrap with `not(...)` to logically invert. Example: `not(isOneOf(['admin','root']))`.

## Builder Equivalents

| Validator | Builder |
|-----------|---------|
| `isEq(v)` | `.isTrue()` for booleans or custom `.custom` | (No universal equality sugar) |
| `isOneOf([...])` | `.oneOf([...])` (if provided in mixins) or custom add | — |
| `contains(x)` | `.contains(x)` | Map / list / string contexts |
| `length([...])` | `.length([...])` | |

## Example

```dart
final product = eskema({
	'state': isOneOf(['draft','live']),
	'tags': optional($isList & listEach($isNonEmptyString)),
});
```

## Where Next

- [Number Validators](./Number-Validators)
- [Presence Validators](./Presence-Validators)
- [Validators Overview](./Validators)
