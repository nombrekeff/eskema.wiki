# Understanding Eskema

High-level map of moving parts: builders, validators, combinators, results.

## Layers

1. Public surface: builder `v()`, functional helpers (`isString()`, `eskema({...})`).
2. Core types: `IValidator`, `Result`, `Expectation`, `Chain` (builder internals).
3. Primitives: type validators, comparison predicates, presence modifiers.
4. Composition: `all/any/none/not/when` + operator sugar.
5. Formatting: message / code override (`withExpectation`, `>`), `.detailed()`.

## Data Flow

Input -> (prefix transformers) -> (coercion) -> validators sequence -> Result (value + expectations)

## Builder vs Functional

Builder focuses on readability & IDE guidance. Functional style good for terse reuse. Both compile down to same validator mechanics.

## Error Aggregation

Structure validators annotate path; `any/none` accumulate multiple expectations for better diagnostics.

## Extending

Custom validators (`validator(fn, expectation: ...)`) & pivots (`CustomPivot`) integrate seamlessly because they adhere to same `IValidator` interface.

## Async Boundary

Core stays sync; wrap async data fetch / uniqueness checks externally and merge results.

See also: [Core Concepts](./Core-Concepts.md), [Builder API Deep Dive](./Builder-API.md), [Combinators](./Combinators.md).
