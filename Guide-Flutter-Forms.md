# Using with Flutter Forms

Integrate Eskema into Flutter form lifecycle for synchronous validation & normalized field values.

## Pattern 1: On Submit

```dart
final formValidator = v().map().schema({
	'email': v().string().trim().toLowerCase().email().build(),
	'password': v().string().lengthMin(8).build(),
}).build();

void submit(Map<String, dynamic> raw) {
	final r = formValidator.validate(raw);
	if (r.isValid) {
		// proceed
	} else {
		// map r.expectations to UI errors
	}
}
```

## Pattern 2: Field-Level Validation

```dart
final emailFieldValidator = v().string().trim().toLowerCase().email().build();

String? emailError(String value) {
	final r = emailFieldValidator.validate(value);
	return r.isValid ? null : r.firstExpectation.message;
}
```

Bind to `TextFormField(validator: emailError)`.

## Pattern 3: State + Normalization

Capture normalized value from `Result.value` to store already trimmed / coerced data.

## Async Checks

Wrap async uniqueness or server-side checks outside Eskema; combine statuses before enabling submit.

## Error Mapping

Group expectations by path; show first per field. Provide fallback generic error for unexpected codes.

See also: [Builder Pattern](./Builder-Pattern.md), [Error Formatting Customization](./Error-Formatting-Customization.md).
