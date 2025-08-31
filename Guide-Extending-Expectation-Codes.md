# Extending Expectation Codes

Expectation codes let you map technical failures to i18n keys or UX buckets. Extend beyond built-ins for domain semantics.

## Strategy

Define a central enum-like constants file of domain codes; use them in custom validators via `Expectation(code: 'user.duplicate_email', message: 'duplicate email')`.

## Minimal Example

```dart
const codeEmailTaken = 'user.email_taken';

IValidator emailNotTaken(Future<bool> Function(String) exists) => validator(
	(value) async {
		if (value is! String) return Result.invalid(expectation: Expectation(message: 'email', code: 'type')); 
		if (await exists(value)) {
			return Result.invalid(expectation: Expectation(message: 'email taken', code: codeEmailTaken));
		}
		return const Result.valid();
	},
	expectation: Expectation(message: 'email taken', code: codeEmailTaken),
);
```

## Mapping to Messages

Make a map `(code -> localized template)`; when formatting, prefer code fallback to raw message.

## Namespacing

Use dotted segments: `domain.entity.error` for grouping; keep stable even if wording changes.

## Testing

Assert codes rather than messages for stability.

See also: [Error Messages & Expectations](./Error-Messages-and-Expectations.md), [Guide: i18n Messages](./Guide-I18n-Messages.md).
