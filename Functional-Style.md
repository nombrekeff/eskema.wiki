# Functional Style

Compose validators directly with functions & combinators—ideal for small reusable pieces.

## Example

```dart
final userValidator = eskema({
	'id': all([
		isString(),
		toIntStrict(),
		isGt(0),
	]),
	'email': all([
		isString(),
		trimString(), // (string transformer; keeps original value, see transformers doc)
		toLowerCaseString(),
		$isEmail,
	]),
	'age': all([
		isString(),
		toIntStrict(),
		isGte(13),
	]).optional(),
});
```

## Patterns

- Pipeline: `all([toString(), stringMatchesPattern(RegExp('^[a-z0-9_-]+
')), isLowerCase()])`.
- OR variants: `any([$isEmail, stringMatchesPattern(RegExp(r'^.+@localhost$'))])`.
- Negation: `not($isStringEmpty)`.
- Length & range: chain length validator after type check.

## Pros / Cons

Pros: concise, easy to factor. Cons: long `all([...])` arrays can get noisy for many steps—consider builder.

## When to Prefer

- Single-field modules exported for reuse.
- Generic combinator libraries.
- Simple transformation + 1–2 constraints.

See also: [Builder Pattern](./Builder-Pattern.md), [Combinators](./Combinators.md).
