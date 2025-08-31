# Cached Validators

Zero-arg validators pre-instantiated with `$` prefix to avoid allocation & improve readability. Equivalent behavior to calling the function each time (e.g. `$isString` vs `isString()`).

## Why Cache

- Avoid constructing identical validator objects inside hot paths.
- Provide mnemonic constants for common predicates & composites.
- Enable quick composition: `$isString & not($isStringEmpty)`.

## Categories

Type: `$isNull`, `$isNotNull`, `$isString`, `$isNumber`, `$isInt`, `$isDouble`, `$isBool`, `$isFunction`, `$isList`, `$isMap`, `$isSet`, `$isIterable`, `$isDateTime`, `$isEnum`, `$isFuture`.

String: `$isLowerCase`, `$isUpperCase`, `$isEmail`, `$isUrl`, `$isStrictUrl`, `$isUuidV4`, `$isIntString`, `$isDoubleString`, `$isNumString`, `$isBoolString`, `$isDate`.

Collection: `$listEmpty`, `$listNotEmpty`.

Derived / Composite: `$isNonEmptyString`, `$optionalNonEmptyString`, `$isNonEmptyList`, `$optionalNonEmptyList`.

## Examples

```dart
final nonEmptyName = $isNonEmptyString > 'Name required';
final optionalTags = ($isNonEmptyList).optional(); // further optional wrap still ok
final urlOrUuid = any([$isUrl, $isUuidV4]);
```

## Custom Cache Pattern

You can define your own `$` constants for frequently reused parametrized validators:

```dart
final RegExp _slugPattern = RegExp(r'^[a-z0-9_-]+$');
final IValidator $isSlug = stringMatchesPattern(_slugPattern);
```

Prefer top-level `final` over `const` when the validator holds runtime data (functions) but remains immutable.

See also: [Performance Tips](./Performance-Tips.md), [Combinators](./Combinators.md), [Builder Pattern](./Builder-Pattern.md).
