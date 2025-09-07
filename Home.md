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

| Topic                                             | Purpose                                      |
| ------------------------------------------------- | -------------------------------------------- |
| [Getting Started](./Getting-Started.md)           | Minimal install + first validation           |
| [Installation](./Installation.md)                 | Dependency & import patterns                 |
| [Core Concepts](./Core-Concepts.md)               | Mental model: Result, Expectation, Validator |
| [Philosophy & Design](./Philosophy-and-Design.md) | Goals & trade‑offs                           |

## Core Building Blocks

| Area                    | Docs                                                                                                                                                                                                                                                                                                        |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Validators Overview     | [Validators](./Validators.md)                                                                                                                                                                                                                                                                               |
| Built‑ins               | [Type](./Type-Validators.md) · [String](./String-Validators.md) · [Number](./Number-Validators.md) · [Date](./Date-Validators.md) · [Comparison](./Comparison-Validators.md) · [Presence](./Presence-Validators.md) · [Structure](./Structure-Validators.md) · [Maps & Lists](./Map-and-List-Validators.md) |
| Combinators             | [any / all / none / not / withExpectation](./Combinators.md)                                                                                                                                                                                                                                                |
| Transformers            | [Overview](./Transformers.md)                                                                                                                                                                                                                                                                               |
| Messages & Expectations | [Customization](./Error-Messages-and-Expectations.md)                                                                                                                                                                                                                                                       |
| Paradigms               | [Functional](./Functional-Style.md) · [Builder](./Builder-Pattern.md) · [API Deep Dive](./Builder-API.md)                                                                                                                                                                                                   |

## Guides & Recipes

| Scenario                    | Guide                                                                   |
| --------------------------- | ----------------------------------------------------------------------- |
| JSON / API Payloads         | [Validating JSON API Payloads](./Guide-Validating-JSON-API-Payloads.md) |
| Reusable Modules            | [Reusable Schema Modules](./Guide-Reusable-Schema-Modules.md)           |
| Nested Lists & Maps         | [Deep Data](./Guide-Nested-Lists-and-Maps.md)                           |
| Flutter Forms               | [Using with Flutter Forms](./Guide-Flutter-Forms.md)                    |
| Custom Transformer          | [Writing a Custom Transformer](./Guide-Custom-Transformer.md)           |
| i18n Messages               | [Internationalizing Messages](./Guide-I18n-Messages.md)                 |
| Performance                 | [Performance Tips](./Performance-Tips.md)                               |
| Extending Expectation Codes | [Extending Codes](./Guide-Extending-Expectation-Codes.md)               |


Full list: see the [Guides Index](./Guides.md).

## Advanced Topics

| Feature               | Docs                                                       |
| --------------------- | ---------------------------------------------------------- |
| Async Validation      | [Async](./Async-Validation.md)                             |
| Conditional Schemas   | [Conditional Validation](./Conditional-Validation.md)      |
| Defensive Programming | [Assertions & Guards](./Defensive-Programming.md)          |
| Error Formatting      | [Customization Hooks](./Error-Formatting-Customization.md) |
| Caching               | [Cached Validators](./Cached-Validators.md)                |

## External API Reference

Browse the generated API docs for every public symbol: 

➡️ https://nombrekeff.github.io/eskema/

Use the wiki (this site) for conceptual guidance; use the generated docs for signatures & inline source notes.

## When (Not) to Use Eskema

Use it when you need: structured failure detail, composable constraints, normalization + validation, or async checks inside the same pipeline. If your needs are limited to a handful of trivial field checks, a few custom `if` statements might be enough—Eskema is intentionally minimal overhead but still an abstraction layer.

## Contributing & Feedback

Feedback, questions, or suggestions are welcome. Open an issue or a discussion—clarity and performance improvements are continually prioritized.

