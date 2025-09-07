# Builder Pattern

The fluent builder (root helper: `b()` / `builder()` or the reusable singleton `$b`) lets you declare a left‑to‑right sequence: choose a type, apply transformers, then add constraints. It itself is an IValidator, so can be used as any other Validator.

```dart
// Full form using root builder explicitly
final userValidatorA = b()
	.map()
	.schema({
		'id': b().string().trim().toIntStrict().gt(0).build(),
		'email': b().string().trim().toLowerCase().email().build(),
	})
	.build();

// Preferred concise form with shortcut helpers
final userValidatorB = $map().schema({
	'id': $string().trim().toIntStrict().gt(0).build(),
	'email': $string().trim().toLowerCase().email().build(),
}).build();
```

## Stages

1. Root: `b()` (or `$b`) no type yet.
2. Focus: `.string() / .int_() / .map() / .list()`.
3. Transform: e.g. `.trim().toIntSafe().collapseWhitespace()`.
4. Constrain: e.g. `.lengthMax(120).oneOf([...])` (after choosing correct builder type).
5. Finalize: `.build()` gives a reusable validator.

## Why Use It

- Readable left‑to‑right data normalization.
- Keeps transformations adjacent to constraints.
- Type‑guided: after `.string()`, only string transformers appear in autocomplete.

## Mixing With Hand-Written Validators

You can drop a built validator anywhere a normal validator is expected (e.g., inside `eskema({...})`).

## Expectation Overrides

Use `error()` inside the chain or the terminator operator `>` on the built validator:

```dart
 $string().email().error('Invalid email').build();
// or
 $string().email().build() > 'Invalid email';
```

Shortcut helpers: `$string()`, `$int()`, `$double()`, `$number()`, `$bool()`, `$map()`, `$list()`, `$set()`, `$iterable()` simply forward to a shared root builder (`$b`). They’re stateless and safe to reuse. Prefer them unless showing the underlying mechanics (`b().string()`) in advanced docs.

See also: [Builder API Deep Dive](./Builder-API.md), [Transformers](./Transformers.md), [Custom Validators](./Custom-Validators.md).
