# Async Validation

Eskema validators are synchronous & pure: given an input they return a `Result` immediately with no side effects. There is currently no built‑in async validator interface.

## Why Sync Only (For Now)

- Keeps every validator trivially composable.
- Enables aggressive inlining & performance (see [Performance Tips](./Performance-Tips.md)).
- Error data stays simple (no partial / pending states).

## Validating Async Sources

Handle asynchrony at the boundary, then pass concrete data to Eskema:

```dart
final payload = await httpClient.getJson(...);
final r = mySchema.validate(payload);
```

For streams or paginated loads, validate each event/chunk after arrival.

## Wrapping Async Steps

If you need transform+validate where transform is async (e.g. DB lookup):

```dart
Future<Result<T>> loadAndValidate<T>(Future<dynamic> future, Validator validator) async {
	final data = await future; // or try/catch here
	return validator.validate(data) as Result<T>;
}
```

## Planned Direction

Potential future extension: optional `AsyncValidator` with a minimal adapter that awaits internal steps then returns a standard `Result`. Until then, keep async concerns outside and feed resolved values into pure validators.

Related: [Conditional Validation](./Conditional-Validation.md), [Core Concepts](./Core-Concepts.md).
