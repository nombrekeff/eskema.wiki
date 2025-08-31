# Handling Partial Updates (PATCH)

Design validators for HTTP PATCH / partial form submissions where only provided fields should be validated & updated.

## Core Principle

Treat absent keys as "leave unchanged" not invalid. Use `.optional()` (builder) or `.optional()` on functional validators. Distinguish between: absent, present null, and present value.

## Simple Patch Schema

```dart
final patchUser = v().map().schema({
	'email': v().string().trim().toLowerCase().email().optional().build(),
	'displayName': v().string().trim().lengthMin(2).lengthMax(50).optional().build(),
	'age': v().string().toIntStrict().gte(13).optional().build(),
}).build();
```

## Reject Explicit Null Unless Allowed

If null means "clear field" require `.nullable()` or a separate branch:

```dart
final patchNullable = v().map().schema({
	'bio': v().string().trim().lengthMax(160).nullable().optional().build(),
});
```

## Detect No-Op Patch

After validation check if payload map is empty; optionally error to force at least one change.

```dart
Result validatePatch(Map payload) {
	if (payload.isEmpty) {
		return Result.invalid(expectation: Expectation(message: 'empty_patch'));
	}
	return patchUser.validate(payload);
}
```

## Conditional Field Coupling

If one field requires another when present:

```dart
final patchPassword = v().map().schema({
	'password': v().string().lengthMin(12).optional().build(),
	'passwordConfirm': v().string().lengthMin(12).optional().build(),
}).build();

Result validatePasswordPatch(Map m) {
	final r = patchPassword.validate(m);
	if (!r.isValid) return r;
	if (m.containsKey('password') || m.containsKey('passwordConfirm')) {
		if (m['password'] != m['passwordConfirm']) {
			return Result.invalid(expectation: Expectation(message: 'password_mismatch'));
		}
	}
	return r;
}

```

### Using `validatePasswordPatch`

You call it with just the fields the client wants to change. Only provided password fields are validated; mismatch returns a single failure.

```dart
final patch = {
	'password': 'SuperSecret123',
	'passwordConfirm': 'SuperSecret123',
};

final r = validatePasswordPatch(patch);
if (r.isValid) {
	// Merge into existing user after hashing
	user.passwordHash = hash(patch['password']);
} else {
	print(r.detailed()); // e.g. password_mismatch
}
```

If only one field arrives (e.g. `{'password': 'x'}`) the mismatch branch triggers because the confirm key is missing; decide whether to treat that as invalid (current behavior) or relax by requiring both keys explicitly before mismatch logic:

```dart
if (m.containsKey('password') && m.containsKey('passwordConfirm')) {
	// compare
}
```

Adjust logic per UX (e.g. allow updating password with a single field when coming from an admin panel).

## Merging Strategy

After validation apply only provided keys to persistent model; skip absent.

## Functional Style Patch

```dart
final patchFn = eskema({
	'email': (isString() & trimString() & toLowerCaseString() & $isEmail).optional(),
	'displayName': (isString() & trimString() & stringLength(min: 2, max: 50)).optional(),
});
```

See also: [Presence Validators](./Presence-Validators.md), [Conditional Validation](./Conditional-Validation.md), [Custom Validators](./Custom-Validators.md).
