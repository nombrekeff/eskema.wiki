# Core Concepts

Foundation pieces you compose everywhere.

## Validator & IValidator

`IValidator` represents a compiled validation pipeline. You call `validate(value)` (sync) or `validateAsync(value)` (if any async parts) to get a `Result`.

## Result

Carries:
- `isValid` / `isNotValid`
- `value` (possibly transformed)
- `expectations` (list) – each an `Expectation`
- Convenience: `firstExpectation`, `.detailed()` (formatted string)

## Expectation

Structured error element:
- `message`: human message or message key
- `code`: optional machine code (for i18n / categorization)
- `path`: added by structure validators (e.g. `user.address.city`)
- `value`: failing value snapshot
- `data`: extra map (domain metadata)

## Composition & Combinators

Use `all`, `any`, `none`, `not`, `withExpectation`, `when` (see [Combinators](./Combinators.md)). Operator sugar: `& | >`.

## Transformers

Pre-validation normalization / coercion (e.g. trim, toIntStrict, toDateTime). In builder they appear before constraints; functional style threads them with `all([...])` or sequencing.

## Presence Modifiers

`optional()` – allow key absence. `nullable()` – treat `null` as valid. Can be stacked.

## Structure Validators

`eskema({...})` builds a map validator; `eskemaStrict({...})` forbids extra keys. Lists: `listEach(validator)`; builder equivalents `$map().schema({...}).build()` / `$list().each(...).build()`. (All `$type()` helpers are sugar over `b().type()`.)

## Error Flow

Validators short‑circuit: first failing branch stops further checks in its sequence. `any` stops on first success. Collected expectations surface for OR/none style where multiple reasons are helpful.

## Caching

Zero‑arg validators exposed as `$isString`, `$isEmail`, etc. (see [Cached Validators](./Cached-Validators.md)).

## Extension

Add custom validators with `validator(fn, expectation: ...)`, custom transformers via builder `.wrap` or `CustomPivot`.

See also: [Understanding Eskema](./Understanding-Eskema.md), [Builder Pattern](./Builder-Pattern.md), [Functional Style](./Functional-Style.md).
