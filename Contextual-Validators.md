# Contextual Validators

Contextual validators allow you to validate a field based on the values of *other* fields in the same object. This is essential for cross-field validation, conditional logic, and dynamic schemas.

These validators are designed to work within `eskema` map validators, as they need access to the parent map object.

---

## `resolve`

The `resolve` validator gives you access to the entire parent map, allowing you to dynamically create a validator based on other field values.

### Example: Cross-field Validation

Imagine a form where `confirmPassword` must match `password`.

```dart
final schema = eskema({
  'password': isString() & not(isEmpty),
  'confirmPassword': resolve((data) {
    final password = data['password'];
    // Return a validator that checks equality with the password field
    return equals(password);
  }),
});

print(schema.validate({
  'password': 'secret',
  'confirmPassword': 'secret'
}).isValid); // true

print(schema.validate({
  'password': 'secret',
  'confirmPassword': 'wrong'
}).isValid); // false
```

### Example: Dynamic Requirements

Require a field only if another field has a specific value.

```dart
final paymentSchema = eskema({
  'type': isString(),
  'creditCardNumber': resolve((data) {
    if (data['type'] == 'credit_card') {
      return isString() & not(isEmpty);
    }
    return null; // No validation needed if not credit card
  }),
});
```

---

## `when`

The `when` validator provides a structured way to apply conditional validation logic. It applies a `then` validator if a `condition` validator passes, otherwise it applies an `otherwise` validator.

### Example

Validate `state` only if `country` is "US".

```dart
final addressSchema = eskema({
  'country': isString(),
  'state': when(
    condition: resolve((data) => data['country'] == 'US' ? isAny : fail('not US')), 
    // Note: A simpler way to check condition on parent is often needed, 
    // but `when` is powerful for checking the value itself or context.
    // A common pattern for checking parent fields in `when` is using `resolve` in the condition.
    
    // However, `when` is often used on the field value itself.
    // To check parent fields, `resolve` is usually the primary tool.
    // Let's look at `when` used with `resolve` for the condition:
    
    condition: resolve((data) => data['country'] == 'US' ? isAny : fail('')),
    then: isString() & not(isEmpty),
    otherwise: noop(), // Optional/Any if not US
  ),
});
```

> **Note:** The `condition` validator in `when` receives the *parent map* if used inside `eskema`.

---

## `switchBy`

The `switchBy` validator allows for polymorphic validation, selecting a schema based on the value of a specific key in the parent map. This is perfect for discriminated unions.

### Example

```dart
final schema = switchBy('type', {
  'business': eskema({
    'taxId': required(isString()) & stringLength([isGte(5)]),
  }),
  'person': eskema({
    'name': required(isString() & stringLength([isGte(5)])),
  }),
});

final result = schema.validate({'type': 'business', 'taxId': '123456789'});
print(result.isValid); // true
```

---

## See Also

- [Conditional Validation](./Conditional-Validation) for other patterns.
- [Structure Validators](./Structure-Validators) for `eskema` map validation.
