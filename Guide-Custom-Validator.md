# Writing a Custom Validator

Companion to [Custom Validators](./Custom-Validators.md) focusing on step-by-step creation, testing, and integration.

## 1. Define Expectation (Optional)
```dart
final codeCapitalized = 'value.capitalized';
```

## 2. Implement
```dart
IValidator isCapitalized() => validator(
  (value) => (value is String && value.isNotEmpty && value[0] == value[0].toUpperCase())
      ? const Result.valid()
      : Result.invalid(expectation: codeCapitalized),
  expectation: codeCapitalized,
);
```

## 3. Provide Builder Sugar
```dart
extension CapitalizedExt on StringBuilder {
  StringBuilder capitalized() => add(isCapitalized());
}
```

## 4. Use
```dart
final nameValidator = v().string().capitalized().lengthMin(2).build();
```

## 5. Test
```dart
void main() {
  final vCap = isCapitalized();
  assert(vCap.validate('Alice').isValid);
  assert(!vCap.validate('alice').isValid);
}
```

## 6. Localize
Map code `capitalized` to translated message via your formatting layer (see [Error Formatting Customization](./Error-Formatting-Customization.md)).

## 7. Performance Tips
- Avoid allocations on success; return `const Result.valid()`.
- Precompile heavy `RegExp` objects.
- Offload expensive I/O; keep validators pure (wrap async outside).

See also: [Guide-Custom-Transformer](./Guide-Custom-Transformer.md), [Builder API Deep Dive](./Builder-API.md).
