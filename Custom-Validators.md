# Custom Validators

Create purpose-built rules for domain logic (e.g. SKU formats, business status). Eskema makes this easy with plain predicates producing `Result` plus an `Expectation` for structured errors.

## Minimal Pattern

```dart
import 'package:eskema/eskema.dart';

IValidator isCapitalized() => validator(
	(value) {
		final ok = value is String && value.isNotEmpty && value[0] == value[0].toUpperCase();
		return ok ? const Result.valid() : Result.invalid(expectation: Expectation(message: 'capitalized'));
	},
	expectation: Expectation(message: 'capitalized'),
);
```

## With Expectation Code

Extend codes for i18n & classification (see [Extending Codes](./Guide-Extending-Expectation-Codes.md)):

```dart
final capitalizedCode = 'value.capitalized';

IValidator isCapitalized() => validator(
	(value) => (value is String && value.isNotEmpty && value[0] == value[0].toUpperCase())
			? const Result.valid()
			: Result.invalid(expectation: capitalizedCode),
	expectation: capitalizedCode,
);
```

## Builder Extension

```dart
extension CapitalizedExt on StringBuilder {
	StringBuilder capitalized() => add(isCapitalized());
}
```

Use: 
* `v().string().capitalized().build();`
* `isCapitalized($isString);`

## Reusable Parametrized Validator

```dart
IValidator matchesPrefix(String prefix) => validator(
	(value) => (value is String && value.startsWith(prefix))
			? const Result.valid()
			: Result.invalid(expectation: Expectation(message: 'prefix:$prefix')),
	expectation: Expectation(message: 'prefix:$prefix'),
);
```

## Composition

Combine with built-ins:

```dart
final skuValidator = (isString() & stringMatchesPattern(RegExp(r'^[A-Z0-9_-]{6,12}$'))) > 'Invalid SKU';
```

## Performance Tips

- Short-circuit early: cheap checks first.
- Reuse `RegExp` instances; compile once at top-level.
- Return `const Result.valid()` when success (avoid new objects).

See also: [Transformers](./Transformers.md), [Builder Pattern](./Builder-Pattern.md), [Error Messages & Expectations](./Error-Messages-and-Expectations.md), [Performance Tips](./Performance-Tips.md).
