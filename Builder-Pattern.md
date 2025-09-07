# Builder Pattern

The fluent builder (root helper: `b()` / `builder()` or the reusable singleton `$b`) lets you declare a left‑to‑right sequence: choose a type, apply transformers, then add constraints. It itself is an IValidator, so can be used as any other Validator.

```dart
final userValidator = b()
	.map()
	.schema({
		'id': b().string().trim().toIntStrict().gt(0).build(),
		'email': b().string().trim().toLowerCase().email().build(),
	})
	.build();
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
 b().string().email().error('Invalid email').build();
// or
 b().string().email().build() > 'Invalid email';
```

See also: [Builder API Deep Dive](./Builder-API.md), [Transformers](./Transformers.md), [Custom Validators](./Custom-Validators.md).
