# String Validators

Validate textual content: length, pattern, case, format (email, url, uuid, date string, etc.). Combine with transformers to normalize first.

---

## Length

| Validator                            | Purpose                 |
| ------------------------------------ | ----------------------- |
| `stringLength([isInRange(min,max)])` | Generic length rule(s). |
| `stringIsOfLength(n)`                | Exact length.           |

Example:

```dart
final password = stringLength([isInRange(12, 64)]);
```

## Content / Pattern

| Validator                      | Purpose                 |
| ------------------------------ | ----------------------- |
| `stringContains(substr)`       | Must contain substring. |
| `stringMatchesPattern(RegExp)` | RegExp match required.  |

## Case

| Validator       | Purpose                  |
| --------------- | ------------------------ |
| `isLowerCase()` | Entire string lowercase. |
| `isUpperCase()` | Entire string uppercase. |

## Format Helpers

| Validator            | Format                            |
| -------------------- | --------------------------------- |
| `isEmail()`          | Basic email regex.                |
| `isUrl(strict:bool)` | URL (optionally requires scheme). |
| `isStrictUrl()`      | Shortcut strict URL.              |
| `isUuidV4()`         | UUID v4 pattern.                  |
| `isIntString()`      | Parses as int.                    |
| `isDoubleString()`   | Parses as double.                 |
| `isNumString()`      | Parses as num.                    |
| `isBoolString()`     | 'true' / 'false'.                 |
| `isDate()`           | ISO-like date/time parseable.     |

## Empty

| Validator         | Purpose                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| `isStringEmpty()` | Exactly empty (length 0). Negate for required: `not(isStringEmpty())` or use `$isNonEmptyString`. |

## Combining

```dart
final username = all([
	$isString,
	stringMatchesPattern(RegExp(r'^[a-z0-9_]{3,16}$')),
	not(isStringEmpty()),
]);
```

## With Transformers

Normalize then validate:

```dart
final normalizedEmail = trim(toLowerCase($isString & email()));
```

## Builder Equivalents

| Validator             | Builder                               |
| --------------------- | ------------------------------------- |
| `stringLength([...])` | `.length([...])`                      |
| `stringIsOfLength(n)` | `.length([isEq(n)])`                  |
| `stringContains(x)`   | `.matches(RegExp('...'))` (or custom) |
| `isLowerCase()`       | `.lowerCase()`                        |
| `isUpperCase()`       | `.upperCase()`                        |
| `isEmail()`           | `.email()`                            |
| `isUrl(strict:true)`  | `.strictUrl()`                        |
| `isIntString()`       | `.intString()`                        |

## Example

```dart
final form = eskema({
	'email': $isString & email(),
	'slug': $isString & stringMatchesPattern(RegExp(r'^[a-z0-9-]{3,50}$')),
	'code': $isString & stringIsOfLength(6),
});
```

## Where Next

- [Number Validators](./Number-Validators.md)
- [Transformers](./Transformers.md)
- [Validators Overview](./Validators.md)
