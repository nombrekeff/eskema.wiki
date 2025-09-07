# Builder API Deep Dive

Detailed mechanics of the root builder (`b()` / `builder()` or the reusable singleton `$b`) for advanced customization. For everyday code prefer the shortcut helpers: `$string()`, `$int()`, `$map()`, etc.—they call into the same root.

## Object Model (Conceptual)

- `RootBuilder b()` / `$b` creates typed builders: `string()`, `int_()`, `number()`, `bool()`, `map()`, `list()`, `dateTime()`, etc.
- Each typed builder is a subclass of `BaseBuilder<ConcreteBuilder, T>` (e.g. `StringBuilder`, `IntBuilder`).
- A hidden `Chain` object accumulates validators & (at most one) coercion transformer.
- `.build()` returns a normal `IValidator` that first runs prefix / coercion transforms then the accumulated validators (short‑circuiting where possible).

## Core Fluent Methods (from BaseBuilder)

- `add(IValidator, {message})` – append a validator (auto-negated if `.not` was used).
- `wrap((IValidator)->IValidator, {message})` – wrap current chain.
- `not` – flips the next added validator via `esk.not`.
- `optional()` / `nullable()` – adapt final validator to accept missing / null values.
- `error(String)` – override message (keeps expectation codes).
- Comparison & membership methods: `oneOf([...])`, `eq(value)`, `deepEq(value)`.
- Numeric mixin adds: `gt / gte / lt / lte / between`.
- Length mixin adds: `lengthMin / lengthMax / lengthRange`.
- String mixin adds: `email()`, `matches(RegExp)`, `lowerCase()`, `upperCase()`, `intString()` … etc.
- Map mixin adds: `schema({...})`, `strict({...})`, `containsKey(k)`, `pluck(k)`, `pluckValue(k)`.
- Transformer mixin adds: `toInt() / toIntStrict() / toIntSafe() / toDouble() / toBool() / toBoolStrict() / toBoolLenient() / toDateTime() / toJson() / toString_()` plus string normalizers (via StringMixin): `trim()`, `collapseWhitespace()`, `toLowerCase()`, `toUpperCase()`.

## Typical Flow

```dart
// Using shortcut helpers
final ageValidator = $string()      // expect original type String
	.trim()                           // normalize
	.toIntStrict()                    // coercion -> IntBuilder
	.gte(18)                          // numeric constraint
	.build();

final emailValidator = $string()
	.trim()
	.toLowerCase()
	.email()
	.error('Invalid email')           // override message
	.build();

// Explicit root form (equivalent)
final ageValidatorAlt = b().string().toIntStrict().gte(18).build();
```

## Custom Transformer (Pivot)

You can create a custom transformation by producing an `IValidator Function(IValidator child)` wrapper and calling `chain.setTransform` indirectly via the public `use` API with a `CustomPivot`.

```dart
import 'package:eskema/validator.dart';
import 'package:eskema/builder.dart';

IValidator stripBracketsPivot(IValidator child) => Validator((value) {
    if (value is! String) return child.validate(value);
    final stripped = value.replaceAll(RegExp(r'^[\[\(\{]|[\]\)\}]$'), '');
    return child.validate(stripped);
});

final idLike = $string().wrap((c) => stripBracketsPivot(c)).lengthMin(1).build();
```

Simpler (string‑only) transformation can use `wrap`:

```dart
extension Strip on StringBuilder {
    StringBuilder stripHashPrefix() => wrap((c) => Validator((v) {
        if (v is String && v.startsWith('#')) {
            return c.validate(v.substring(1));
        }

        return c.validate(v);
    }));
}

final tagValidator = $string().stripHashPrefix().lengthMin(1).build();
```

## Custom Constraint

Create a regular validator and expose it through an extension that calls `add`:

```dart
IValidator isCapitalized() => validator(
	(value) {
        return (value is String && value.isNotEmpty && value[0] == value[0].toUpperCase())
			? const Result.valid()
			: Result.invalid(expectation: Expectation(message: 'capitalized'))
    },
	expectation: Expectation(message: 'capitalized'),
);

extension CapitalizedExt on StringBuilder {
	StringBuilder capitalized() => add(isCapitalized());
}
```

## Error Customization

Two main approaches:

```dart
$string().email().error('Bad email').build();            // builder stage
$string().email().build() > 'Bad email';                 // after build via operator
```

The `error()` helper preserves expectation codes and swaps the final message.

## Reuse & DRY Modules

```dart
Validator emailField() => $string().trim().toLowerCase().email().build();

final userSchema = $map().schema({
	'email': emailField(),
	'age': $string().toIntStrict().gte(18).build(),
}).build();
```

## Performance Notes

- Put cheap type checks early; heavy regex / length chains later.
- Only one coercion pivot executes; additional pivots compose (see `Chain.setTransform`).
- Reuse built validators across requests (no captured mutable state).

## Extending with JSON / Map Value Extraction

Use `pluckValue(key)` to pivot to a child value and continue with a generic builder (allowing type coercion):

```dart
final userIdValidator = $map().pluckValue('id').toIntStrict().gt(0).build();
```

`pluck(key)` keeps the builder focused on the map shape (not pivoting the value) for further structural operations.

See also: [Builder Pattern](./Builder-Pattern.md), [Custom Validators](./Custom-Validators.md), [Performance Tips](./Performance-Tips.md), [Transformers](./Transformers.md).
