# Error Messages & Expectations

Eskema collects rich failure details as a list of `Expectation` objects. Each expectation is self‑describing and path‑aware enabling precise UI messaging, localization, analytics and remediation hints.

---

## Expectation Shape

| Field     | Type    | Purpose                                                                      |
| --------- | ------- | ---------------------------------------------------------------------------- |
| `message` | String  | Human text (default or overridden).                                          |
| `code`    | String? | Machine key (see [Extending Codes](./Guide-Extending-Expectation-Codes.md)). |
| `path`    | String? | Dot / bracket path (e.g. `.user.age`, `[2].email`).                          |
| `data`    | Map?    | Structured context (limits, pattern, etc.).                                  |
| `value`   | dynamic | Offending value (or sub-value for nested).                                   |

## Codes

Codes live in `ExpectationCodes` (see source) and follow `domain.issue` naming: `value.range_out_of_bounds`, `structure.unknown_key`, `logic.predicate_failed`.

Benefits:

- Localization mapping
- Grouping
- Stable API for clients (mobile/web) to map to UI hints

## Aggregation

Validators produce a `Result` containing 0..n expectations. Combinators aggregate:

- `all([...])` collects every failing branch (stop early on first failure of chain segment).
- `any([...])` returns first success else merges failures (one per branch tried).
- `none([...])` succeeds only if all children fail (it may emit a synthetic expectation when logic inverted).
- Shape validators (`eskema`, `listEach`) rewrite child expectation paths with field/index segments.

```dart
final user = eskema({
	'id': $isNonEmptyString,
	'age': optional(toInt(isInRange(0,120))),
});

final res = user.validate({'id':'','age':'999'});
print(res.expectationCount); // 2
for (final e in res.expectations) { print(e.description); }
// .id: lowercase string & not empty (example message)
// .age: between 0 and 120 inclusive
```

## Overriding Messages

Use the `>` operator (`withExpectation`) or builder `.error()` to replace the user-facing message while preserving codes & data.

```dart
final name = ($isString & not(isStringEmpty())) > Expectation(message: 'name required');
print(name.validate('').detailed());
```

For transformers many factories accept `message:` to override the expectation when coercion fails (see [Transformers](./Transformers.md)).

## Builder Overrides

```dart
final schema = v().map().schema({
	'email': v().string().email().error('valid email required').build(),
	'age': v().string().toInt().gte(18).error('18+').optional().build(),
}).build();
```

Chaining further validators after an override keeps earlier codes for downstream steps — only the override node gets replaced.

## Path Construction

- Map fields: prefixed with `.<key>`.
- List elements: `[index]` appended.
- Nested: `[2].items[0].id` etc.

Formatting helpers (`result.detailed()`) already include path in each line.

## Serializing

`Expectation.toJson()` returns a compact map suitable for API error payloads. Example shape:

```json
{
	"message": "greater than or equal to 18",
	"code": "value.range_out_of_bounds",
	"path": ".age",
	"data": { "operator": ">=", "limit": 18 }
}
```

## Extending Codes

Custom validators can define `code` & `data`:

```dart
IValidator isPrime() => validator(
	(v) => v is int && _isPrime(v),
	(v) => Expectation(
		message: 'prime number',
		value: v,
		code: 'value.prime_required',
		data: {'candidate': v},
	),
);
```

Document new codes in a team appendix or extend `ExpectationCodes` if broadly reused.

## Formatting

See [Error Formatting Customization](./Error-Formatting-Customization.md) for how to build multi-line human logs.

## Tips

- Keep messages concise; place dynamic limits in `data`.
- Use codes for machine semantics; messages can change for UX without breaking clients.
- Avoid leaking sensitive data; scrub or omit `value` or parts of `data` server-side if necessary.

## Where Next

- [Error Formatting Customization](./Error-Formatting-Customization.md)
- [Validators Overview](./Validators.md)
- [Transformers](./Transformers.md)
