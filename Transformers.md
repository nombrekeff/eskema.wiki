# Transformers

Transformers normalize / coerce raw input **before** downstream validators run. They let you:

- Accept broader input shapes (e.g. strings that look like numbers) and work with a canonical type.
- Layer post‑coercion constraints (`toInt(... & gte(0))`).
- Compose lightweight normalization steps (trim, collapse whitespace, case folding) without mutating caller data.

They never throw; failure to coerce just funnels a null (or an invalid branch) into the chain, producing expectations like any other validator.

---

## Core Ideas

Every transformer wraps a `child` validator:

```dart
final age = toInt(gte(18));
print(age.isValid('19')); // true -> '19' parsed to 19 then gte(18)
print(age.isValid('abc')); // false -> pre-check fails -> expectation
```

Patterns:

- Coerce then constrain: `toDouble(isLte(99.9) & isGte(0))`
- Coerce then allow null: `toDateTime(isDateInPast()).nullable()`
- Normalize then validate: `trim(isNonEmptyString())`
- Field pivot then coerce: `getField('qty', toInt(gte(1)))`
- Map reshape then validate: `pickKeys(['id','email'], eskema({...}))`

## Failure Model

A transformer typically has a guard (OR of primitive validators) before the mapping. If the guard fails, mapping never happens. If mapping returns `null`, the child sees `null` (and usually fails unless nullable/optional). If you pass a `message:` argument the resulting expectation message overrides the underlying one while preserving original code/data.

## Number Transformers

| Function | Accepts | Canonical Result | Notes |
|----------|---------|------------------|-------|
| `toInt(child)` | int, double, int-like string | int | Doubles truncated; whitespace trimmed. |
| `toIntStrict(child)` | int, int-like string | int | Rejects doubles (`12.0`). |
| `toIntSafe(child)` | int, int-like string (strict) | int | Adds 53‑bit safe range guard. |
| `toDouble(child)` | double, int, double-like string | double | Ints promoted. |
| `toNum(child)` | num, num-like string | num | Returns `int` or `double` parse result. |
| `toBigInt(child)` | BigInt, int, int-like string | BigInt | Via `BigInt.tryParse`. |

Example:

```dart
final quantity = toInt(gte(1));
print(quantity.isValid('5'));   // true
print(quantity.isValid(' 7 ')); // true (trimmed)
print(quantity.isValid('zero')); // false
```

## Boolean Transformers

| Function | Accepted Forms | Strictness |
|----------|----------------|-----------|
| `toBool(child)` | bool, 1/0, 'true'/'false' | Standard |
| `toBoolStrict(child)` | bool, 'true'/'false' | Rejects 1/0 & variants |
| `toBoolLenient(child)` | bool, 1/0, many textual toggles (yes/no, on/off, t/f, y/n, 1/0) | Most permissive |

```dart
final enabled = toBool(isTrue());
print(enabled.isValid('true')); // true
print(enabled.isValid(1));      // true
print(enabled.isValid('yes'));  // false (needs lenient)

final enabledLenient = toBoolLenient(isTrue());
print(enabledLenient.isValid('yes')); // true
```

## String Transformers / Normalizers

Two styles:
1. Type pivot (requires `isString()`): `trim(child)`, `toUpperCase(child)` etc.
2. Inline normalizers that pass through non-strings unchanged (builder only helpers): `trimString(...)`, `collapseWhitespace(...)`, `toLowerCaseString(...)`, `toUpperCaseString(...)`.

| Function | Purpose |
|----------|---------|
| `toString(child)` | Force `toString()` call on anything. |
| `trim(child)` | Strip leading/trailing whitespace. |
| `toLowerCase(child)` | Lowercase ASCII letters. |
| `toUpperCase(child)` | Uppercase ASCII letters. |
| `split(sep, child)` | Split string into List<String>. |
| `collapseWhitespace(child)` | Collapse internal runs + trim. (Builder uses `collapseWhitespace()`). |

Example:

```dart
final sku = trim(toUpperCase(all([isString(), length([isInRange(3, 10)])])));
print(sku.isValid('  abC ')); // true -> becomes 'ABC'
```

## Date / Time Transformer

| Function | Accepts | Result |
|----------|---------|--------|
| `toDateTime(child)` | DateTime, ISO-8601-like string | DateTime |

```dart
final pastDate = toDateTime(isDateInPast());
print(pastDate.isValid('2020-01-01')); // true (assuming today later)
print(pastDate.isValid('not-a-date')); // false
```

## JSON Transformer

| Function | Accepts | Result |
|----------|---------|--------|
| `toJsonDecoded(child)` | JSON string, Map, List | Map or List |

```dart
final payload = toJsonDecoded(eskema({'id': $isNonEmptyString}));
print(payload.isValid('{"id":"x"}')); // true
print(payload.isValid('{"id":""}'));  // false
```

## Map / Structure Transformers

| Function | Purpose |
|----------|---------|
| `pickKeys(keys, child)` | Keep only subset of keys (if present). |
| `pluckKey(key, child)` | Pivot map[key] as new value. |
| `flattenMapKeys(delimiter, child)` | Flatten nested maps into dotted keys. |
| `getField(key, inner)` | (Validator) Validate nested field & map path. |

```dart
final picked = pickKeys(['id','email'], eskema({'id': $isNonEmptyString, 'email': $isString & email()}));
print(picked.isValid({'id':'u1','email':'a@b.c','extra':1})); // true (extra ignored)

final qty = getField('qty', toInt(gte(1)));
print(qty.isValid({'qty':'5'})); // true
```

## Utility Transformers

| Function | Purpose |
|----------|---------|
| `defaultTo(value, child)` | If input is `null`, use `value`. Then pass to `child`. |

```dart
final status = defaultTo('draft', isString());
print(status.validate(null).value); // 'draft'
```

## Custom Pivot

Use the low-level `transform(fn, child)` (from `transformers/core.dart`) for bespoke coercions, returning a new value. Return `null` to signal failure.

```dart
IValidator toTrimmedNonEmpty() => transform((v) => v is String ? v.trim() : v, all([isString(), not($isStringEmpty)]));
```

## Builder Equivalents

Builder methods mirror transformers with a fluent surface:

| Builder | Underlying | Notes |
|---------|------------|-------|
| `.toInt()` | `toInt` | Idempotent if already coerced. |
| `.toIntStrict()` | `toIntStrict` |  |
| `.toIntSafe()` | `toIntSafe` | 53‑bit guard. |
| `.toDouble()` | `toDouble` |  |
| `.toNum()` | `toNum` | Numeric (int or double). |
| `.toBigInt()` | `toBigInt` |  |
| `.toBool()` | `toBool` |  |
| `.toBoolStrict()` | `toBoolStrict` |  |
| `.toBoolLenient()` | `toBoolLenient` |  |
| `.toDateTime()` | `toDateTime` |  |
| `.toJson()` | `toJsonDecoded` | Decodes JSON string / identity on Map/List. |
| `.trim()` | `trimString` | Non-destructive if not a String. |
| `.collapseWhitespace()` | `collapseWhitespace` |  |
| `.toLowerCase()` | `toLowerCaseString` |  |
| `.toUpperCase()` | `toUpperCaseString` |  |
| `.pick([...])` | `pickKeys` | Map subset. |
| `.pluck(key)` | `pluckKey` | Keeps Map builder type. |
| `.pluckValue(key)` | `pluckKey` | Pivots to value builder. |
| `.flattenKeys('.')` | `flattenMapKeys` | Delimiter configurable. |
| `.use(pivot)` | custom | Inject CustomPivot. |

Example:

```dart
final product = v().map().schema({
  'sku': v().string().trim().toUpperCase().lengthMin(3).build(),
  'qty': v().string().trim().toInt().gte(1).build(),
  'active': v().toBoolLenient().build(),
}).build();

print(product.validate({'sku':' abc ','qty':'5','active':'yes'}).isValid); // true
```

## Tips

- Place presence modifiers (`optional()`, `nullable()`) AFTER all coercions when using builder.
- Prefer strict variants (`toIntStrict`, `toBoolStrict`) when rejecting loosely formatted input early matters.
- Use lenient only at the boundary layer; downstream code benefits from predictable canonical types.
- Chain normalization before expensive async validators to reduce unnecessary async calls.

## Where Next

- [Validators Overview](./Validators)
- [Builder Pattern](./Builder-Pattern)
- [Error Messages & Expectations](./Error-Messages-and-Expectations)
- [Custom Validators](./Custom-Validators)
