# Philosophy & Design

Core ideas guiding Eskema’s API & implementation.

## Goals

- Expressive but minimal surface area.
- Predictable performance (no hidden async inside core validators).
- Composable primitives over monolithic mega-validators.
- Clear separation of normalization (transformers) and validation.

## Trade-offs

- No built-in async validators (simplicity) vs potential duplicating wrapper code externally.
- Single coercion in builder: simpler reasoning over type flow vs needing wrap for multi-step complex coercions.
- Explicit optional / nullable: a bit more typing for clarity over implicit null acceptance.

## Principles

- Data first: always return transformed value on success.
- Fail loud: surface structured expectation list not boolean flags.
- Favor pure functions: deterministic, side-effect-free validators enable caching.
- Opt-in complexity: advanced features (custom pivots, conditional) do not burden simple cases.

## Extensibility

Encouraged via custom validators & transformers; minimal internal friend APIs.

## Evolution

Add new helpers as thin sugar over stable primitives; avoid breaking core combinators.

See also: [Core Concepts](./Core-Concepts.md), [Understanding Eskema](./Understanding-Eskema.md).
