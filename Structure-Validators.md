# Structure Validators

Validate nested Maps and Lists with path-aware expectations. Integrates presence modifiers (see [Presence Validators](./Presence-Validators.md)).

---

## Map Schemas: `eskema`

`eskema({...})` validates a Map against per-key validators. Missing keys produce expectations unless the validator is `optional(...)`. Null values are skipped when validator is `nullable(...)`.

```dart
final user = eskema({
	'id': $isNonEmptyString,
	'email': $isString & email(),
	'age': optional(toInt(isInRange(0,130))),
});

final ok = user.validate({'id':'u1','email':'a@b.c'});
final bad = user.validate({'id':'','email':'bad'});

print(ok.isValid);       // true
print(bad.detailed());   // .id + .email paths
```

## Strict Schemas: `eskemaStrict`

Adds unknown key detection on top of `eskema`.

```dart
final strictUser = eskemaStrict({'id': $isNonEmptyString});
print(strictUser.isValid({'id':'u1'}));                 // true
print(strictUser.isValid({'id':'u1','extra':1}));       // false (unknown key)
```

## Positional Lists: `eskemaList`

Validate fixed-length lists by position.

```dart
final pair = eskemaList([$isString, $isInt]);
print(pair.isValid(['a', 2]));    // true
print(pair.isValid(['a', 'b']));  // false second
print(pair.isValid([1, 2]));      // false first
```

## Uniform Lists: `listEach`

Validate every element with a single validator.

```dart
final tags = listEach($isNonEmptyString);
print(tags.isValid(['a','b']));  // true
print(tags.isValid(['','b']));   // false
```

## Path Formatting

Failures include field / index path segments: `.user.age`, `[2]`, `[2].email` enabling precise UI messages.

## Builder Equivalents

| Validator | Builder | Notes |
|-----------|---------|-------|
| `eskema({...})` | `v().map().schema({...}).build()` | Standard map schema |
| `eskemaStrict({...})` | `v().map().strict({...}).build()` | Unknown key rejection |
| `listEach(v)` | `v().list().each(v)` (if list builder exists) or manual map context | For simple element validation prefer direct validator |
| `eskemaList([...])` | (No direct alias) | Combine manual validation if needed |
| Presence modifiers | `.optional()`, `.nullable()` | After transforms |

## Combining With Transformers

```dart
final product = v().map().schema({
	'sku': v().string().trim().toUpperCase().lengthMin(3).build(),
	'qty': v().string().trim().toInt().gte(1).build(),
	'tags': v().list().each($isNonEmptyString).optional().build(),
}).build();
```

## Tips

- Prefer `eskemaStrict` for public API input (safeguard against unexpected keys).
- Keep business logic validators (e.g. cross-field) separated; you can layer a second pass if needed.
- Use transformers to pivot nested map fragments before applying constraints (see [Transformers](./Transformers.md)).

## Where Next

- [Map & List Validators](./Map-and-List-Validators.md)
- [Presence Validators](./Presence-Validators.md)
- [Transformers](./Transformers.md)
