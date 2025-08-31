# Internationalizing Messages (i18n)

Localize errors by treating `Expectation.code` as the translation key and `message` as developer-friendly fallback.

## Data Model

`Expectation(message: 'invalid email', code: 'email.invalid', data: {'min': 8})`.

## Flow

1. Run validation -> collect expectations.
2. For each, lookup `code` in localization map.
3. Interpolate placeholders from `data` (min/max, etc.).
4. Fallback: if no code or missing entry, use `message`.

## Example Mapper
```dart
String localize(Expectation e, Map<String,String> bundle) {
	final tmpl = e.code != null ? bundle[e.code] : null;
	return tmpl ?? e.message ?? 'invalid';
}
```

## Best Practices

- Keep codes stable (don't bake language words into codes if they may change).

See also: [Extending Codes](./Guide-Extending-Expectation-Codes.md), [Error Formatting Customization](./Error-Formatting-Customization.md).
