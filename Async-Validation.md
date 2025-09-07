# Async Validation

Eskema supports mixing synchronous and asynchronous validators in the same chain. Any validator/combinator may return either a `Result` or a `Future<Result>`. You call:

* `validate(value)` for purely synchronous chains (throws `AsyncValidatorException` if any async validator is present).
* `validateAsync(value)` for both sync or mixed async chains (always returns `Future<Result>`).

This keeps the fast path (all‑sync) zero‑`await` while enabling async lookups, network calls, or delays when needed.

## Creating Async Validators

Wrap logic in a `Validator` whose function is `async`:

```dart
IValidator asyncPass() => Validator((value) async {
	await Future.delayed(const Duration(milliseconds: 5));
	return Result.valid(value);
});

IValidator asyncFail(String msg) => Validator((value) async {
	await Future.delayed(const Duration(milliseconds: 5));
	return Result.invalid(value, expectations:[Expectation(message: msg, value: value)]);
});
```

## Using With Combinators

All core combinators (`all`, `any`, `none`, `not`, `when`) propagate async values. Examples (excerpt from tests):

```dart
final v = all([
	isString(),
	asyncPass(),
	validator((v) => v == 'ok', (v) => Expectation(message: '== ok', value: v)),
]);

final r = await v.validateAsync('ok');
print(r.isValid); // true
```

Short‑circuiting semantics are preserved: `all` stops on first failure; `any` stops on first success; `when` can use an async condition function.

## Synchronous Guardrails

Calling `validate()` on a chain that contains an async validator throws `AsyncValidatorException`. This helps catch accidental use of `validate()` on asynchronous pipelines early.

Purely synchronous chains are safe via either `validate()` or `validateAsync()`.

## Pattern: Boundary Async + Pure Subschemas

Prefer to keep most validators synchronous; only introduce async where needed (e.g., uniqueness checks, remote existence, rate limits). Compose those few async validators inside otherwise sync chains.

## Example: Conditional Async Field

```dart
final schema = eskema({
	'country': isOneOf(['USA','Canada']),
	'postal': when(
		asyncPass(), // async condition
		then: stringIsOfLength(5) > const Expectation(message: 'len5'),
		otherwise: stringIsOfLength(6) > const Expectation(message: 'len6'),
	),
});

final r = await schema.validateAsync({'country':'USA','postal':'12345'});
```

## Tips

* Use async only for IO / time‑dependent checks; keep CPU predicates sync.
* In tests prefer short delays (<10ms) for determinism.
* Surface deterministic messages/codes just like sync validators.

Related: [Conditional Validation](./Conditional-Validation.md), [Performance Tips](./Performance-Tips.md), [Core Concepts](./Core-Concepts.md).
