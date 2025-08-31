# Built-in Validators

Catalog of the core predicate validators shipped with Eskema. For composition patterns see [Validators Overview](./Validators.md) and for pre-validation coercions see [Transformers](./Transformers.md).

For a complete list check the [Docs](https://nombrekeff.github.io/eskema/)

---

## Categories

| Category | Examples | Notes |
|----------|----------|-------|
| Type | `isString()`, `isInt()`, `isMap()`, `isList()`, `isDateTime()` | Prefer cached `$isString` etc for zero‑arg reuse. |
| Comparison (numbers) | `isGt(5)`, `isGte(0)`, `isLt(10)`, `isLte(100)`, `isInRange(1,9)` | Range validators attach structured data. |
| Equality | `isEq(value)`, `isDeepEq(collection)` | Deep variant handles Lists/Maps/Sets. |
| Membership | `isOneOf([...])` | Accepts iterable of allowed values. |
| Contains | `contains(x)` | Works for strings & iterables. |
| Length | `length([...])`, `stringLength([...])`, `listLength([...])` | Pass inner validators over numeric length. |
| String Shape | `stringIsOfLength(n)`, `stringContains('foo')`, `stringMatchesPattern(r'^..$')` | All assert string first. |
| String Case / Format | `isLowerCase()`, `isUpperCase()`, `isEmail()`, `isUrl()`, `isStrictUrl()`, `isUuidV4()` | URL strict requires scheme. |
| Parsing Predicates | `isIntString()`, `isDoubleString()`, `isNumString()`, `isBoolString()`, `isDate()` | Pure format checks (no coercion). |
| Date / Time | `isDateBefore()`, `isDateAfter()`, `isDateBetween()`, `isDateSameDay()`, `isDateInPast()`, `isDateInFuture()` | Operate on `DateTime` values. Combine with `toDateTime` to parse strings. |
| Presence | `optional(v)`, `nullable(v)` | See [Presence Validators](./Presence-Validators.md). |
| Structure | `eskema({...})`, `eskemaStrict({...})`, `eskemaList([...])` | Nested path-aware errors. |
| Collections | `listEach(v)`, `listIsOfLength(n)`, `listContains(x)`, `listEmpty()` | See [Map & List Validators](./Map-and-List-Validators.md). |
| Map Keys/Values | `containsKey(k)`, `containsKeys([...])`, `containsValues([...])` | All assert map first. |
| Combinators | `all([...])`, `any([...])`, `none([...])`, `not(v)`, `withExpectation(v,msg)` | Operators: `&`, `|`, `>`. |
| Utility Wrappers | `validator(fn, errFn)` | Build bespoke predicate quickly. |

## Cached Zero‑Arg Validators

For hot paths reuse instances via `$` prefixed constants (import `validators/cached.dart` through umbrella `validators.dart`).

| Cached | Equivalent | Type |
|--------|-----------|------|
| `$isString` | `isString()` | String type |
| `$isInt` | `isInt()` | Int type |
| `$isDouble` | `isDouble()` | Double type |
| `$isNumber` | `isNumber()` | num type |
| `$isBool` | `isBool()` | bool type |
| `$isList` | `isList()` | List type |
| `$isMap` | `isMap()` | Map type |
| `$isDateTime` | `isDateTime()` | DateTime type |
| `$isEmail` | `isEmail()` | Email format |
| `$isIntString` | `isIntString()` | Int parseable string |
| `$isDoubleString` | `isDoubleString()` | Double parseable string |
| `$isNumString` | `isNumString()` | Num parseable string |
| `$isBoolString` | `isBoolString()` | Bool parseable string |
| `$isDate` | `isDate()` | Date/time parseable string |
| `$isNonEmptyString` | `$isString & not(isStringEmpty())` | Convenience (string & not empty) |

## Typical Combinations

| Intent | Example |
|--------|---------|
| Non-empty trimmed string | `trim(all([$isString, not(isStringEmpty())]))` → or builder: `v().string().trim().not.empty()` |
| Positive integer (string or int input) | `toInt(isGte(1))` |
| Enum member | `isOneOf(['draft','live','archived'])` |
| Optional future date | `optional(toDateTime(isDateInFuture()))` |
| Strict map with required id/email | `eskemaStrict({'id': $isNonEmptyString, 'email': $isString & email()})` |

## Builder Equivalents (Selected)

| Predicate | Builder | Notes |
|-----------|---------|-------|
| `isString()` | `.string()` (typed builder start) | Typically start chain with `v().string()` or field method `.string('field')`. |
| `isInt()` | `.int()` | After `.toInt()` coercion type builder is `IntBuilder`. |
| `isGt(0)` | `.gt(0)` | numeric mixin |
| `isInRange(1,9)` | `.between(1,9)` | inclusive ends |
| `isEmail()` | `.email()` | string mixin |
| `isUrl(strict:true)` | `.strictUrl()` | or `.url(strict: true)` |
| `not(isStringEmpty())` | `.not.empty()` | Empty mixin + negation flag |
| `optional(v)` | `.optional()` (at end) | Apply after transforms. |
| `nullable(v)` | `.nullable()` | Apply after transforms. |
| `toInt(isGte(0))` | `.toInt().gte(0)` | Coercion then constraint. |
| `eskema({...})` | `v().map().schema({...}).build()` | For nested maps. |

## Example

```dart
final user = eskemaStrict({
	'id': $isNonEmptyString,
	'age': optional(toInt(isInRange(0, 130))),
	'email': $isString & email(),
});

print(user.validate({'id':'u1','email':'a@b.c'}).isValid); // true
print(user.validate({'id':'','email':'bad'}).detailed());  // shows id + email failures
```

## Where Next

- [Presence Validators](./Presence-Validators.md)
- [Map & List Validators](./Map-and-List-Validators.md)
- [Transformers](./Transformers.md)
- [Builder Pattern](./Builder-Pattern.md)
- [Error Messages & Expectations](./Error-Messages-and-Expectations.md)
