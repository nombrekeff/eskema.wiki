# Combinators

Compose simple validators into richer logic. All combinators return an `IValidator` and can be chained with `& | >` operators as well.

| Function                                     | Purpose                    | Short Description                                                       |
| -------------------------------------------- | -------------------------- | ----------------------------------------------------------------------- |
| `all([...])`                                 | AND sequence               | Every validator must succeed (later validators see transformed value)   |
| `any([...])`                                 | OR list                    | First success returns; failures accumulate expectations if all fail     |
| `none([...])`                                | NONE / NOR                 | Fails if any inner validator succeeds                                   |
| `not(v)`                                     | Negation                   | Inverts success; repackages expectations with `logic.not_expected` code |
| `withExpectation(v, Expectation)`            | Message override wrapper   | Preserves underlying codes, injects new message                         |
| `throwInstead(v)`                            | Exception mode             | Throws `ValidatorFailedException` on failure                            |
| `when(condition, then: ..., otherwise: ...)` | Conditional (parent-aware) | Branches based on another field in same map                             |

## all

Sequential AND; transformations thread through:

```dart
final normalized = all([
	toString(),                      // ensures value is a String
	stringMatchesPattern(RegExp(r'^user_')), // pattern check
]);
```

If an element is async, remaining validators are awaited sequentially.

## any

Accept first success; gather all failures otherwise:

```dart
final emailLocalOrNormal = any([
	$isEmail,
	stringMatchesPattern(RegExp(r'^.+@localhost$')),
]);
```

## none

Ensure no provided validator passes:

```dart
final notReserved = none([
	isEq('class'),
	isEq('enum'),
	isEq('var'),
]);
```

## not

Invert a validator. Useful for simple negations or building higher-level macros.

```dart
final nonEmptyList = not($listEmpty);
```

## withExpectation

Wrap to customize message / code while keeping internal logic:

```dart
final positive = withExpectation(isGt(0), Expectation(message: 'Must be > 0', code: 'num.gt')); 
```

## throwInstead

Turn a validator into exception-throwing form (imperative APIs):

```dart
final strictEmail = throwInstead($isEmail);
try { strictEmail.validate('bad'); } catch (e) { /* handle */ }
```

## when

Conditional field validator inside `eskema({...})` maps; `condition` runs on parent map (works with builder schemas created via `b().map().schema({...}).build()`).

```dart
final user = eskema({
	'type': $isString,
	'quota': when(isEq('pro'), then: isInt(), otherwise: isEq(null)),
});
```

## Operators (&, |, >)

Syntactic sugar over core combinators for binary composition & message override:

| Operator | Meaning | Equivalent | Notes |
| -------- | ------- | ---------- | ----- |
| `a & b`  | AND     | `all([a,b])` | Left result's transformed value feeds into right (if left valid) |
| `a \| b` | OR      | `any([a,b])` | Returns early on first success; if both fail collects expectations |
| `v > msg`| Override message | `withExpectation(v, Expectation(message: msg))` | Keeps codes from inner failures |

Example:

```dart
final nonEmptyLowerEmail = (
	$isString & not($isStringEmpty) & $isEmail
) > 'Invalid email';

final idValidator = (
	(isInt() | (isString() & toIntStrict())) & isGt(0)
); // accept int or int-like string then ensure >0
```

Precedence: Dart evaluates `&` before `|` following normal operator rules? Actually `&` and `|` are bitwise operators with same precedence; when overloaded for validators they still keep language precedence (left-to-right). Use parentheses to make intent explicit when mixing.

Message overrides apply at the outermost `>` only; inner `>` can wrap subchains if you want granular messages.

```dart
final complex = (
	(isInt() & isGt(0)) > 'positive-int'
) | (
	(isString() & toIntStrict() & isGt(0)) > 'positive-int-string'
);
```

See also: [Conditional Validation](./Conditional-Validation.md), [Custom Validators](./Custom-Validators.md), [Presence Validators](./Presence-Validators.md).
