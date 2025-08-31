# Presence Validators

Control how missing keys and null values are treated (maps) and how null input is interpreted (standalone values). Complements shape validators in [Structure Validators](./Structure-Validators.md).

---

## Concepts

| Modifier | Meaning (Map Field) | Missing Key | Null Value | Empty String |
|----------|---------------------|-------------|------------|--------------|
| (default) | Required | Fails | Passes only if underlying validators pass (null usually fails) | Depends on validators |
| `optional(v)` | Field optional | Ignored (treated valid) | Valid only if validators pass (null usually fails) | Depends |
| `nullable(v)` | Null allowed | Fails (still required) | Always valid (skips child validators) | Depends |
| `optional(nullable(v))` | Optional & null allowed | Ignored | Always valid | Depends |

Remember: empty string is NOT null. If you want to accept empty string treat it explicitly (e.g. `isStringEmpty()` OR pattern) or transform it.

## Standalone Usage

```dart
final maybeString = nullable($isString);
print(maybeString.isValid(null));   // true
print(maybeString.isValid('x'));    // true
print(maybeString.isValid(10));     // false
```

## Map Field Semantics

```dart
final schema = eskema({
	'name': $isNonEmptyString,                 // required
	'nickname': optional($isString),           // may be absent
	'bio': nullable($isString),                // must exist; may be null
	'avatar': optional(nullable($isString)),   // may be missing or null
});

print(schema.isValid({'name':'A'})); // true (others optional)
print(schema.isValid({'name':'A','bio':null})); // true
print(schema.isValid({'nickname':'x'})); // false (name required)
```

## Combining With Transformers

Apply optional/nullable AFTER coercions in builder chains:

```dart
final account = v().map().schema({
	'age': v().string().trim().toInt().gte(18).optional().build(),
	'middle': v().string().trim().nullable().build(),
});
```

If you put `.optional()` before `.toInt()` the transform would not run when value present; keep transforms first.

## Non-Empty Strings

There is no `nonEmpty()` shortcut; use negated empty validator:

```dart
final name = $isString & not(isStringEmpty());
// builder equivalent
final nameB = v().string().not.empty().build();
```

Convenience constant: `$isNonEmptyString`.

## Tips

- Treat null differently from missing: design explicit client contract.
- Keep transformations before presence modifiers in builder.
- For list / map nested structures presence applies per field, not recursively.

## Where Next

- [Structure Validators](./Structure-Validators.md)
- [Map & List Validators](./Map-and-List-Validators.md)
- [Validators Overview](./Validators.md)
