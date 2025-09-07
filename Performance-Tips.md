# Performance Tips

Eskema aims for low overhead; you can keep it fast with a few habits.

## Reuse Validators

Build once, reuse many times. Avoid constructing inside tight loops.

## Use Cached (`$`) Validators

Prefer `$isString` over `isString()` for micro reductions & clarity.

## Normalize Early

Cheap filters (type checks) first; push expensive regex / parsing later.

## Avoid Redundant Work

Don’t re-check type after successful coercion; rely on builder’s staged model.

## Short-Circuit Friendly Ordering

Place most likely failing predicate early to exit sooner in `all` chains.

## Keep Custom Validators Tiny

Return `const Result.valid()` on success; reuse compiled `RegExp`.

## Async Validators

Keep the hot path synchronous. Only introduce async validators for true IO/latency (e.g. database uniqueness, network lookups). Mixed chains force use of `validateAsync()`—group async steps near the end to allow earlier cheap failures to short‑circuit without awaiting.

See also: [Cached Validators](./Cached-Validators.md), [Guide-Benchmarking](./Guide-Benchmarking.md).
