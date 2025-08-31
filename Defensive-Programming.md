# Defensive Programming

Use Eskema to harden boundaries (API inputs, form payloads, config files) while keeping internal code lean.

## Boundary First

Validate at ingress (controller / service entry) then trust shape internally.

## Fail Fast

Short, shallow schemas that reject invalid types before deep/expensive rules.

## Layered Validation

1. Shape & presence.
2. Type & basic constraints (length, range).
3. Domain rules (cross-field, uniqueness).

## Avoid Over-Validation

Skip redundant checks once shape is enforced (e.g. don't re-check `isString` downstream).

## Clear Messages / Codes

Use expectation codes (see [Extending Codes](./Guide-Extending-Expectation-Codes.md)) to classify errors for logging / translation.

## Sanitization vs Rejection

Transform trivial fixable input (trim whitespace) but reject ambiguous data (malformed dates) to avoid silent corruption.

## Logging

Log summarized failures (codes + path) not full sensitive values.

See also: [Performance Tips](./Performance-Tips.md), [Custom Validators](./Custom-Validators.md).
