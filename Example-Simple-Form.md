# Simple Form Example

Demonstrates validating a minimal user registration form payload (e.g. JSON / Map from UI) using both builder and functional styles.

## Fields

| Field    | Rules                                      |
| -------- | ------------------------------------------ |
| email    | required, trimmed, lowercase, email format |
| password | required, length 8-64                      |
| age      | optional, if present must parse int >= 13  |

## Builder Style

```dart
final registerValidator = v().map().schema({
	'email': v().string().trim().toLowerCase().email().build(),
	'password': v().string().lengthMin(8).lengthMax(64).build(),
	'age': v().string().toIntStrict().gte(13).optional().build(),
}).build();

final result = registerValidator.validate({
	'email': '  USER@Example.com  ',
	'password': 'Secr3tPass',
	'age': '15',
});

if (result.isValid) {
	print('ok');
} else {
	print(result.detailed());
}
```

## Functional Style

```dart
final registerValidatorFn = eskema({
	'email': isString() & trimString() & toLowerCaseString() & $isEmail,
	'password': isString() & stringLength(min: 8, max: 64),
	'age': (isString() & toIntStrict() & isGte(13)).optional(),
});
```

## Handling Errors

```dart
final r = registerValidator.validate(data);
if (!r.isValid) {
	for (final e in r.expectations) {
		print('${e.message} path=${e.path} code=${e.code}');
	}
}
```

## Custom Message

```dart
final passwordValidator = v().string().lengthMin(8).error('Password too short').build();
```

See also: [Examples Index](./Examples.md), [Builder Pattern](./Builder-Pattern.md), [Functional Style](./Functional-Style.md), [Error Messages & Expectations](./Error-Messages-and-Expectations.md).
