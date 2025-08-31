# Use Preferred Paradigm

Eskema supports both functional and builder styles. Use whichever maximizes readability for the current context; you can mix them freely.

## Functional Style (Compositional)

```dart
final userValidator = eskema({
	'id': isString() & stringLength(min: 1),
	'age': isString() & toIntStrict() & isGte(18),
});
```

Pros:
- Minimal ceremony; direct combinator expressions.
- Easy to factor into pure functions returning validators.
Cons:
- Transformation order can be less visually linear when nesting.
- Harder for newcomers to see pipeline vs conditions.

## Builder Style (Fluent)

```dart
final userValidator = v().map().schema({
	'id': v().string().trim().lengthMin(1).build(),
	'age': v().string().toIntStrict().gte(18).build(),
}).build();
```

Pros:
- Left‑to‑right normalization & constraints.
- Autocomplete surfaces only valid operations for current type.
Cons:
- Slightly more verbose for trivial rules.

## Choosing

- Use functional for tiny reusable modules (e.g. `isUuidV4 & not(isUpperCase())`).
- Use builder for complex field pipelines (multi-step transform + constraints) or when team finds fluent style clearer.
- Mix: builder inside schema, exported functional validators for single-field reuse.

## Interoperability

Built validators (from either style) are plain `IValidator` objects; chain them with `&`, `|`, `>` or embed within schemas interchangeably.

See also: [Functional Style](./Functional-Style.md), [Builder Pattern](./Builder-Pattern.md), [Performance Tips](./Performance-Tips.md).
