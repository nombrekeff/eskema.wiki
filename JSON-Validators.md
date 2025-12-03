# JSON Validators

Validators specifically designed for working with JSON structures (Maps with String keys and Lists). These are useful when validating decoded JSON payloads where you want to enforce structure before diving into field-level validation.

---

## JSON Structure

| Validator | Purpose |
|-----------|---------|
| `isJsonContainer()` | Validates that value is either a `Map` or a `List`. |
| `isJsonObject()` | Validates that value is a `Map` with `String` keys. |
| `isJsonArray()` | Validates that value is a `List`. |

```dart
final payload = isJsonObject();
print(payload.isValid({'a': 1})); // true
print(payload.isValid([1, 2]));   // false
```

## JSON Object Content

| Validator | Purpose |
|-----------|---------|
| `jsonHasKeys(['a', 'b'])` | Validates that the JSON object contains all specified keys. |

```dart
final user = jsonHasKeys(['id', 'name']);
print(user.isValid({'id': 1, 'name': 'Bob'})); // true
print(user.isValid({'id': 1}));                // false
```

## JSON Array Content

| Validator | Purpose |
|-----------|---------|
| `jsonArrayLength(min: 1, max: 5)` | Validates the length of the JSON array. |
| `jsonArrayEvery(v)` | Validates that every element in the array satisfies validator `v`. |

```dart
final tags = jsonArrayEvery(isString());
print(tags.isValid(['a', 'b'])); // true
print(tags.isValid(['a', 1]));   // false
```

---

## See Also

- [Structure Validators](./Structure-Validators) for detailed schema validation.
- [Type Validators](./Type-Validators) for basic type checks.
