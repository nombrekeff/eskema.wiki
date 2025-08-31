# Conditional Validation

Run certain validators only when a predicate passes. Eskema does not ship special helpers yet; compose with plain Dart.

## Pattern 1: Pre‑Filter Before Validate

```dart
Result validateUser(Map<String, dynamic> map) {
	final base = userSchema.validate(map);
	if (!base.isValid) return base;

	// Extra rule only if user is active
	if (map['isActive'] == true) {
		return (eskema({
			'lastLogin': isDateInPast(),
		})).validate(map);
	}
	return base;
}
```

## Pattern 2: Wrap a Conditional Validator

```dart
Validator conditional(Validator v, bool Function(dynamic) test) => validator(
	(value) => test(value) ? v.validate(value) : const Result.valid(),
	expectation: ExpectationCodes.custom('conditional'),
);
```

Use:

```dart
final mustHaveTaxIdIfBusiness = conditional(
	eskema({'taxId': isString() & stringLength(min: 5)}),
	(m) => m is Map && m['type'] == 'business',
);
```

## Pattern 3: Branch Schemas

```dart
Validator dispatching(Map<String, Validator> byType) => validator((value) {
	if (value is! Map) return Result.invalid(expectation: ExpectationCodes.isMap);
	final type = value['type'];
	final v = byType[type];
	return v?.validate(value) ?? Result.invalid(expectation: ExpectationCodes.custom('unknown_type'));
});
```

## Future Helper Ideas

Potential ergonomics (not yet implemented):

- `when(bool Function(data), Validator)`
- `whenField(String key, bool Function(fieldValue), Validator)`

See also: [Async Validation](./Async-Validation.md), [Core Concepts](./Core-Concepts.md), [Custom Validators](./Custom-Validators.md).
