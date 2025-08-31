# Map & List Validators

Helpers focused on collection membership, length, and map key/value presence. Complements structural schemas in [Structure Validators](./Structure-Validators.md).

---

## Map Key / Value Presence

| Validator | Purpose |
|-----------|---------|
| `containsKey('k')` | Map has key `k`. |
| `containsKeys(['a','b'])` | Map has all listed keys. |
| `containsValues([1,2])` | Map contains each listed value at least once. |

```dart
final hasAuth = containsKeys(['id','email']);
print(hasAuth.isValid({'id':1,'email':'x'})); // true
print(hasAuth.isValid({'id':1}));             // false
```

Use inside schemas to guard optional nested maps:

```dart
final metaHasVersion = containsKey('version') & getField('version', $isInt);
```

## Map Reshaping (Transform Style)

See [Transformers](./Transformers.md) for `pickKeys`, `pluckKey`, `flattenMapKeys`, `pluckValue` (builder only convenience).

## List Length

| Validator | Purpose |
|-----------|---------|
| `listIsOfLength(n)` | Exact length. |
| `listLength([isGte(1)])` | Constraint sequence over length. |
| `listEmpty()` | Empty list. |

```dart
final exactlyTwo = listIsOfLength(2);
print(exactlyTwo.isValid(['a','b'])); // true
print(exactlyTwo.isValid(['a']));     // false
```

## List Contents

| Validator | Purpose |
|-----------|---------|
| `listEach(v)` | Every element passes `v`. |
| `listContains(x)` | At least one element equals `x`. |

```dart
final tags = listEach($isNonEmptyString);
final hasAdmin = listContains('admin');
```

## Mixed Position Lists

`eskemaList([...])` enforces positional types (see [Structure Validators](./Structure-Validators.md)).

## Builder Notes

Builder exposes `.list()` then `.each(v)` (if available in your version) or you can nest manual validators. Presence modifiers apply per field when using a map schema around the list.

Example:

```dart
final config = v().map().schema({
	'roles': v().list().each($isNonEmptyString).optional().build(),
}).build();
```

## Tips

- For large lists, keep element validator cheap (transform once then reuse where possible).
- Prefer `listEach` over manual indexing loops for readability & consistent path formatting.
- Combine `listEach` with transformers for element coercion: `listEach(toInt(isGte(0)))`.

## Where Next

- [Structure Validators](./Structure-Validators.md)
- [Validators Overview](./Validators.md)
- [Transformers](./Transformers.md)
