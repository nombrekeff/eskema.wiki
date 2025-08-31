# Getting Started

Welcome! This guide walks you from zero to a working validation flow with **Eskema**. No prior knowledge of the library is assumed. You will learn what Eskema does, how to install it, the two authoring styles (functional & builder), how to read results, handle optional / nullable fields, apply transformations, and run async checks.

---

## 1. What Is Eskema?

Eskema is a small, composable toolkit for validating and transforming structured data (maps / JSON-like payloads, form inputs, DTOs). It produces rich failure output: not just messages, but expectation codes and contextual data you can format or localize.

You can write schemas as a set of pure functions (functional style) or with a fluent builder (builder style). They interoperate—pick whichever reads best per case.

## 2. Install

Add the dependency to your `pubspec.yaml`:

```bash
$ dart pub add eskema
```

```yaml
dependencies:
	eskema: ^<latest>
```

Then import:

```dart
import 'package:eskema/eskema.dart';
```

Check the generated API reference if you want symbol-level docs: https://nombrekeff.github.io/eskema/

## 3. Your First Validation (Functional Style)

```dart
import 'package:eskema/eskema.dart';

void main() {
	final userValidator = eskema({
		'id': all([isString(), not($isEmptyString)]),
		'email': all([isString(), email()]),
		'age': isInt() & gte(18), // You can use operators instead of all, any, and other combinators
	});

	final input = {'id': 'u_1', 'email': 'alice@example.com', 'age': 34};

	final result = userValidator.validate(input);

	if (result.isValid) {
		print('Valid ✅');
	} else {
		print(result.detailed()); // formatted multi-line summary
	}
}
```

If you comment out `age` or make it a string, the output will show each failing expectation with a path (like `.age`) and code (e.g. `number.range` or `type.mismatch`).

## 4. Same Schema (Builder Style)

```dart
final userEskema = v().map().schema({
    'id': v().string().not.empty().build(),
    'email': v().string().email().build(),
    'age': v().int_().gte(18).optional().build(),
}).build();

final result = userSchema.isValid({
	'id': 'u_1',
	'email': 'alice@example.com',
	'age': 34,
});
```

The builder feels natural when you have many fields, conditional sections, or shared configuration.

## 5. Optional vs Nullable

| Modifier                | Meaning (Map Field) | Missing Key                | Key Present = null             | Empty String (for string validators)                 |
| ----------------------- | ------------------- | -------------------------- | ------------------------------ | ---------------------------------------------------- |
| `nullable()`            | Null is accepted    | Still required             | Valid                          | Valid (string rules still run unless further checks) |
| `optional()`            | Key may be absent   | Treated as valid (skipped) | Invalid (unless also nullable) | Valid                                                |
| `nullable().optional()` | Both behaviors      | Valid                      | Valid                          | Valid                                                |

Functional style equivalents: `nullable(v)` / `optional(v)` wrappers.

Example:

```dart
final validator = eskema({
	'nickname': isString().optional(),      // may be missing
	'middle': isString().nullable(),        // must exist; may be null
	'bio': isString().nullable().optional() // either missing or null or string
});
```

## 6. Transforming Data Before Validation

Transformers normalize / coerce input values before later validators run.

Functional:
```dart
final v = isString() & trim() & toInt() & gte(0);
final v = all([isString(), trim(), toInt(), gte(0)]);
```

Builder:
```dart
final orderSchema = v().string().trim().toInt().gte(1);
```

If coercion fails (e.g. `toInt` on a non-numeric string) an expectation is added with a type or format code.

Common transformers: `trim()`, `collapseWhitespace()`, `toInt()`, `toDouble()`, `toBool()`, `toDateTime()`, `toJson()` (decode JSON string), `pluckValue()` (builder), `pickKeys()` (builder) and more (see [Transformers](./Transformers.md)).

## 7. Combinators (Logic Composition)

| Combinator                    | Purpose                                |
| ----------------------------- | -------------------------------------- |
| `all([...])`                  | All validators must pass (logical AND) |
| `any([...])`                  | At least one passes (logical OR)       |
| `none([...])`                 | All must fail                          |
| `not(v)`                      | Negate another validator               |
| `withExpectation(v, message)` | Attach / override message              |

Builder handles negation via `.not`: `v().string().not.empty()`.

## 8. Reading Failures

`Result` exposes:
```dart
result.isValid;            // bool
result.expectations;       // List<Expectation>
result.expectationCount;   // int
print(result.description); // human friendly single-line description
print(result.detailed());  // human friendly multi-line summary
```

Each `Expectation` has `message`, `code`, optional `data`, and a `path` (e.g. `.items[2].price`). Customize formatting via [Error Formatting Customization](./Error-Formatting-Customization.md).

## 9. Async Validation

Mix sync and async seamlessly; the schema becomes async only if needed.

```dart
IValidator isUniqueEmail() => Validator((value) async {
	final isEmailUnique = await fakeLookup(value);
	return isEmailUnique
			? Result.valid(value)
			: Result.invalid(value, expectations: [Expectation(message: 'unique email', value: value)]);
});

final signupSchema = eskema({
    'email': v().string().email().add(isUniqueEmail()).build()
});

final r = await signupSchema.validateAsync({'email': 'alice@example.com'});
```

If you call `validate()` on a validator containing async logic you get an `AsyncValidatorException` directing you to `validateAsync()`.

## 10. Debugging & Messages

Override message at any point:

Functional:
```dart
final v = (isString() & nonEmpty()) > Expectation(message: 'name required');
```

Builder:
```dart
final v = v().string().nonEmpty().error('name required').build();
```

## 11. Next Steps

| Area                   | Where to Go                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| All built-ins          | [Built-in Validators](./Built-in-Validators.md)                                                                                 |
| Transformers deep dive | [Transformers](./Transformers.md)                                                                                               |
| Conditional logic      | [Conditional Validation](./Conditional-Validation.md)                                                                           |
| Performance & caching  | [Performance Tips](./Performance-Tips.md)                                                                                       |
| Formatting & i18n      | [Error Messages & Expectations](./Error-Messages-and-Expectations.md) & [Internationalizing Messages](./Guide-I18n-Messages.md) |
| Extensions             | [Custom Validators](./Custom-Validators.md) & [Writing a Custom Transformer](./Guide-Custom-Transformer.md)                     |

Happy validating! Continue with the [Quick Start](./Quick-Start.md) for a narrated end‑to‑end walkthrough.
