<div align="center">

# Eskema

Robust, composable, and fast validation & transformation for Dart.

</div>

---

Eskema helps you define clear, maintainable validation logic for maps / JSON-like payloads, forms, DTOs, config objects, and more. It embraces two complementary styles:

1. A concise functional style (pure validator composition).
2. A fluent builder pattern for large or evolving schemas.
3. And an experimental class-based approach (_minimal_)

Both styles interoperate—pick what reads best per module.

## Why Eskema?

| Need                        | Eskema Approach                                                               |
| --------------------------- | ----------------------------------------------------------------------------- |
| Expressive constraints      | Rich built‑ins + composable combinators (`any`, `all`, `none`, `not`, `when`) |
| Transformation + validation | First-class transformers (coercion, parsing, normalization) before checks     |
| Helpful failure output      | Structured expectations with codes & data + customizable formatting           |
| Async scenarios             | Seamless sync/async mixing—schema auto-upgrades to async when needed          |
| Extensibility               | Simple primitives: implement a validator / transformer and plug it in         |

No magic reflection, no codegen dependency—just composable functions & lightweight objects.

## Quick Glimpse

```dart
import 'package:eskema/eskema.dart';

// Prefer the shortcut helpers ($map, $string, $int, ...) for brevity.
// You can still use b().string() etc. — both produce identical validators.
final userSchema = $map().schema({
	'id': $string().not.empty().build(),
	'email': $string().email().build(),
	'age': $int().gte(18).optional().build(),
	// Kept one root form for contrast:
	'nickname': b().string().lengthMax(30).optional().build(),
}).build();

final input = {
	'id': 'u_123',
	'email': 'someone@example.com',
	'age': 42,
};

final result = userSchema.validate(input); // or validateAsync for mixed async chains
if (result.isValid) {
	print('OK');
} else {
	print(result.detailed());
}
```

Prefer functional composition? Equivalent core chain:

```dart
final userValidator = eskema({
	'id': $isString & not($isStringEmpty, message: 'user id required'),
	'email': $isString & $email,
	'age': $isInt & gte(18, message: 'must be 18+'),
	'nickname': optional(isString() & maxLength(30)),
});
```

Async validators: wrap an `async` function in `Validator((v) async { ... })` and call `validateAsync(...)` (see Async Validation guide).

Shortcut note: `$string()` is equivalent to `b().string()`, `$int()` to `b().int_()`, `$map()` to `b().map()`, etc. Prefer the `$` form in docs & production code unless you specifically need a fresh root via `b()` for fluent chaining decisions at runtime.

## Start Here

| Topic                                          | Purpose                                      |
| ---------------------------------------------- | -------------------------------------------- |
| [Getting Started](./Getting-Started)           | Minimal install + first validation           |
| [Installation](./Installation)                 | Dependency & import patterns                 |
| [Core Concepts](./Core-Concepts)               | Mental model: Result, Expectation, Validator |
| [Philosophy & Design](./Philosophy-and-Design) | Goals & trade‑offs                           |

## Core Building Blocks

| Area                    | Docs                                                                                                                                                                                                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Validators Overview     | [Validators](./Validators)                                                                                                                                                                                                                                                          |
| Built‑ins               | [Type](./Type-Validators) · [String](./String-Validators) · [Number](./Number-Validators) · [Date](./Date-Validators) · [Comparison](./Comparison-Validators) · [Presence](./Presence-Validators) · [Structure](./Structure-Validators) · [Maps & Lists](./Map-and-List-Validators) |
| Combinators             | [any / all / none / not / withExpectation](./Combinators)                                                                                                                                                                                                                           |
| Transformers            | [Overview](./Transformers)                                                                                                                                                                                                                                                          |
| Messages & Expectations | [Customization](./Error-Messages-and-Expectations)                                                                                                                                                                                                                                  |
| Paradigms               | [Functional](./Functional-Style) · [Builder](./Builder-Pattern) · [API Deep Dive](./Builder-API)                                                                                                                                                                                    |

## Guides & Recipes

| Scenario                    | Guide                                                                |
| --------------------------- | -------------------------------------------------------------------- |
| JSON / API Payloads         | [Validating JSON API Payloads](./Guide-Validating-JSON-API-Payloads) |
| Reusable Modules            | [Reusable Schema Modules](./Guide-Reusable-Schema-Modules)           |
| Nested Lists & Maps         | [Deep Data](./Guide-Nested-Lists-and-Maps)                           |
| Flutter Forms               | [Using with Flutter Forms](./Guide-Flutter-Forms)                    |
| Custom Transformer          | [Writing a Custom Transformer](./Guide-Custom-Transformer)           |
| i18n Messages               | [Internationalizing Messages](./Guide-I18n-Messages)                 |
| Performance                 | [Performance Tips](./Performance-Tips)                               |
| Extending Expectation Codes | [Extending Codes](./Guide-Extending-Expectation-Codes)               |


Full list: see the [Guides Index](./Guides).

## Advanced Topics

| Feature               | Docs                                                       |
| --------------------- | ---------------------------------------------------------- |
| Async Validation      | [Async](./Async-Validation)                                |
| Conditional Schemas   | [Conditional Validation](./Conditional-Validation)         |
| Defensive Programming | [Assertions & Guards](./Defensive-Programming)             |
| Error Formatting      | [Customization Hooks](./Error-Formatting-Customization)    |
| Caching               | [Cached Validators](./Cached-Validators)                   |
| Serialization         | [Encoding and Serialization](./Encoding-and-Serialization) |
| JSON Serialization    | [JSON Encoding and Decoding](./JSON-Encoding-and-Decoding) |

## External API Reference

Browse the generated API docs for every public symbol: 

➡️ https://nombrekeff.github.io/eskema/

Use the wiki (this site) for conceptual guidance; use the generated docs for signatures & inline source notes.

## When (Not) to Use Eskema

Use it when you need: structured failure detail, composable constraints, normalization + validation, or async checks inside the same pipeline. If your needs are limited to a handful of trivial field checks, a few custom `if` statements might be enough—Eskema is intentionally minimal overhead but still an abstraction layer.

## Contributing & Feedback

Feedback, questions, or suggestions are welcome. Open an issue or a discussion—clarity and performance improvements are continually prioritized.

