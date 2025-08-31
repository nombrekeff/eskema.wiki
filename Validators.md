# Validators Overview

Validators are the primitive building blocks in Eskema. Each validator inspects a value and returns a `Result` (see [Core Concepts](./Core-Concepts.md)) describing success or a collection of failing expectations.

---

## Core Traits

Every validator:

- Accepts a dynamic value (or specific type after coercion).
- Produces a `Result` (sync) or `Future<Result>` (async).
- May carry flags: `nullable` / `optional` (see [Presence Validators](./Presence-Validators.md)).
- Composes with other validators using logical operators / [Combinators](./Combinators.md).

## Creating Validators

Most are factory helpers like `isString()`, `gte(0)`, `email()`, or cached constants like `$isString` (see [Built-in Validators](./Built-in-Validators.md) and [Cached Validators](./Cached-Validators.md)).

```dart
import 'package:eskema/eskema.dart';

void basic() {
	final v1 = isString();                 // checks type String
	final v2 = isInt() & gte(10);          // AND (same as all([...]))
	final v3 = any([isBool(), isInt()]);   // OR combinator

	print(v1.validate('hi').isValid); // true
	print(v2.validate(7).isValid);    // false (gte fails)
	print(v3.validate(true).isValid); // true
}
```

## Shape / Structure

Use `eskema` to validate map fields (see [Structure Validators](./Structure-Validators.md)).

```dart
void structure() {
	final user = eskema({
		'id': $isNonEmptyString,                // cached: string & not empty
		'email': $isString & email(),
		'age': optional(isInt() & gte(18)),      // may be missing
	});

	final ok = user.validate({'id': 'u1', 'email': 'a@b.c'});
	final bad = user.validate({'id': '', 'email': 'nope'});

	print(ok.isValid);         // true
	print(bad.isValid);        // false
	print(bad.detailed());     // shows .id and .email issues
}
```

## Lists

`listEach(v)` validates each element; `listIsOfLength(n)` checks length (see [Map & List Validators](./Map-and-List-Validators.md)).

```dart
void listExample() {
	final tagList = $isList & listEach($isNonEmptyString);
	print(tagList.isValid(['a', 'b']));    // true
	print(tagList.isValid(['', 'b']));     // false
}
```

## Optional vs Nullable (Recap)

```dart
final schema = eskema({
	'maybe': optional($isString),   // missing => valid, null => invalid
	'maybeNull': nullable($isString), // missing => invalid, null => valid
	'either': optional(nullable($isString)), // missing OR null => valid
});
```

## Combinators

| Name | Operator | Purpose | Example |
|------|----------|---------|---------|
| `all([...])` | `a & b` | AND chain (aggregate failures) | `isInt() & gte(0)` / `all([isInt(), gte(0)])` |
| `any([...])` | `a \| b` | OR (first success wins) | `isBool() \| isInt()` / `any([isBool(), isInt()])` |
| `none([...])` | — | All must fail | `none([isString(), isInt()])` |
| `not(v)` | builder: `.not` | Negation | `not(isString())` / `v().not.string()` |
| `withExpectation(v,msg)` | `v > Expectation(...)` | Attach / override expectation | `(isString() & not($isStringEmpty)) > Expectation(message: 'name required')` |

Notes:
1. `&` and `|` are left-associative; use parentheses for clarity when mixing: `(a & b) | c`.
2. The `>` operator does not modify previous expectation codes—only the message (and optional data if provided).
3. Short‑circuiting: `&` stops at first failure; `|` stops at first success. Internally, Eskema only accumulates expectations from the failing branch(es) to reduce allocations.
4. Builder `.not` sets a temporary negation flag for the next added validator only: `v().string().not.empty()`.

Under the hood these combinators are optimized to minimize allocations and only collect expectations on necessary paths for performance.

## Messages & Expectation Codes

Each failure attaches an `Expectation` containing (see also [Error Messages & Expectations](./Error-Messages-and-Expectations.md) and [Extending Expectation Codes](./Guide-Extending-Expectation-Codes.md)):

| Field | Meaning |
|-------|---------|
| `message` | Human-friendly description |
| `code` | Machine-friendly code (see `expectation_codes.dart`) |
| `data` | Structured context (e.g. `{'min': 5}`) |
| `path` | Where it failed (`.user.age`) |

Override a message (advanced formatting: [Error Formatting Customization](./Error-Formatting-Customization.md)):

```dart
final name = (isString() & not($isStringEmpty)) > Expectation(message: 'name required');
print(name.validate('').detailed());
```

## Transformers + Validators

Mix normalizers before checks (see [Transformers](./Transformers.md)):

```dart
final quantity = (isString() & trim() & toInt() & gte(1));
print(quantity.isValid(' 5 '));   // true 
print(quantity.isValid(' zero')); // false - not a parsable int
```

## Async Example

```dart
IValidator isEmailUnique() => Validator((value) async {
	final emailIsUnique = await checkIsUnique(value);
	return emailIsUnique
			? Result.valid(value)
			: Result.invalid(value, expectations: [Expectation(message: 'unique', value: value)]);
});

Future<void> asyncExample() async {
	final validEmail = isString() & email() & isEmailUnique();

	final res = await validEmail.validateAsync('taken@example.com');

	print(res.isValid); // false
}
```

## Builder Equivalents

Most concepts have a fluent analog (see [Builder Pattern](./Builder-Pattern.md) & [Builder API](./Builder-API.md)):

```dart
final productEskema = v().map().schema({
	'sku': v().string().upperCase().lengthMin(3).build(),
	'title': v().string().not.empty().build(),                  // non-empty via negated empty()
	'description': v().string().not.empty().optional().build(), // optional field (key can be missing, can't be null)
	'qty': v().string().trim().toInt().gte(1).build(),          // string -> trimmed -> int >= 1
}).build();

final result = productEskema.validate({
	'sku': 'ABC',
	'title': 'Widget',
	'qty': '5',
});
print(result.isValid); // true
```

## Where Next

Dive deeper:

- [Built-in Validators](./Built-in-Validators.md)
- [Transformers](./Transformers.md)
- [Error Messages & Expectations](./Error-Messages-and-Expectations.md)
- [Combinators](./Combinators.md)
- [Custom Validators](./Custom-Validators.md)

Proceed when you’re ready.
