# Reusable Schema Modules

Encapsulate groups of fields / rules for reuse across feature boundaries.

## Example Module

```dart
Validator emailField() => v().string().trim().toLowerCase().email().build();

Validator idField() => v().string().toIntStrict().gt(0).build();
```

## Using in Multiple Schemas

```dart
final userValidator = v().map().schema({
	'id': idField(),
	'email': emailField(),
}).build();

final newsletterValidator = v().map().schema({
	'email': emailField(),
	'subscribe': v().bool().build(),
}).build();
```

## Parameterized Module

```dart
Validator stringEnum(Set<String> allowed) => v().string().trim().build() & any(allowed.map(isEq).toList());
```

See also: [Builder Pattern](./Builder-Pattern.md), [Custom Validators](./Custom-Validators.md), [Performance Tips](./Performance-Tips.md).
