# Error Formatting Customization

Control how aggregated expectations become human-readable strings or API payloads. Eskema ships a default formatter (`buildValidationMessage` / `.detailed()`) you can adapt or replace.

---

## Built-in Helpers

| Function                                | Purpose                                     |
| --------------------------------------- | ------------------------------------------- |
| `buildValidationMessage(result)`        | Valid vs invalid unified message.           |
| `buildValidationFailureMessage(result)` | Multi-line detailed failure listing.        |
| `Result.detailed()`                     | Extension calling `buildValidationMessage`. |

Output sample (truncated):

```
Validation failed (errors: 2) for value (Map): {id: , age: 999}
	1) .id: lowercase string & not empty [code=value.length_out_of_range]
	2) .age: between 0 and 120 inclusive [code=value.range_out_of_bounds]
```

## Parameters

| Param             | Meaning                                    |
| ----------------- | ------------------------------------------ |
| `maxValueLength`  | Truncate printed root value.               |
| `maxErrorsToList` | Limit listed expectations (adds ellipsis). |

## Custom Formatting

You can build richer JSON or localized strings by iterating `result.expectations`.

```dart
Map<String, dynamic> toApiError(Result r) => {
	'valid': r.isValid,
	if (!r.isValid) 'errors': r.expectations.map((e) => e.toJson()).toList(),
};
```

Or group by path:

```dart
Map<String,List<Map<String,Object?>>> groupByPath(Result r) {
	final map = <String,List<Map<String,Object?>>>{};
	for (final e in r.expectations) {
		final p = e.path ?? '';
		map.putIfAbsent(p, () => []).add(e.toJson());
	}
	return map;
}
```

## Localizing

Localization strategy:
1. Keep simple English messages in validators.
2. Map `code` -> i18n key (`value.range_out_of_bounds` → `error.range_out_of_bounds`).
3. Use `data` to fill placeholders (e.g. `{min}`, `{max}`).

```dart
String localize(Expectation e, Messages m) {
	final template = m.lookup(e.code ?? 'unknown');
	return interpolate(template, e.data ?? const {});
}
```

## Redacting Sensitive Data

If values may include secrets:

```dart
String safeDetailed(Result r) {
	if (r.isValid) return 'Valid';
	final clone = Result.invalid('<redacted>', expectations: r.expectations);
	return buildValidationFailureMessage(clone, maxValueLength: 10);
}
```

Alternatively drop `value` inside each expectation when serializing.

## Advanced: Streaming / Large Error Sets

For very large schemas you might want early streaming of failures. You can process expectations incrementally by modifying structure validators; otherwise rely on `maxErrorsToList` to avoid log floods.

## Tips

- Keep machine payloads (JSON) and human logs separate concerns.
- Provide stable codes; allow message wording to evolve.
- Limit listed errors in production logs for noisy inputs.

## Where Next

- [Error Messages & Expectations](./Error-Messages-and-Expectations.md)
- [Validators Overview](./Validators.md)
- [Transformers](./Transformers.md)
