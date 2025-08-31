# Writing a Custom Transformer

Transformers normalize data before validators run (trim, parse int, decode JSON). Custom transformers fit when you need bespoke coercion or cleanup.

## Strategy Options

1. Lightweight "wrap" (pure mapping) using builder `.wrap`.
2. Full coercion (affects subsequent type) using `CustomPivot` and `.use(pivot)`.

## Simple Wrap Transformer

```dart
extension StripCurrency on StringBuilder {
	StringBuilder stripDollar() => wrap((child) => Validator((value) {
        if (value is String && value.startsWith('[0m')) { // example stray prefix
            return child.validate(value.replaceAll('\u001b[0m', ''));
        }

        return child.validate(value);
    }));
}
```

## Custom Coercion (Pivot)

```dart
CustomPivot toIsoDatePivot() => CustomPivot(
	(child) => Validator((value) {
		if (value is String) {
			try {
				final dt = DateTime.parse(value);
				return child.validate(dt);
			} catch (_) {}
		}
		return Result.invalid(expectation: Expectation(message: 'isoDate'));
	}),
	kind: 'isoDate',
);

final createdAt = v().string().use(toIsoDatePivot()).inPast().build();
```

## When to Use Pivot vs Wrap

Use pivot when subsequent methods must see the new type (e.g. `DateTimeBuilder` methods). Use wrap for same-type cleanup.

## Pitfalls

- Avoid side effects (pure functions only).
- Keep error info structured: prefer expectation codes over raw strings for i18n.
- One coercion per chain; multiple pivots compose but can drop post validators if replaced.

See also: [Builder API Deep Dive](./Builder-API.md), [Custom Validators](./Custom-Validators.md), [Performance Tips](./Performance-Tips.md).
