# Eskema Language Specification (`esk`)

The Eskema Language (often referred to as `esk`) is a compact, domain-specific string format used to represent complex validation rules.

It allows you to declaratively define validation logic, making it ideal for storing schemas in databases, transmitting rules over APIs, or authoring schemas in configuration files. This page details the complete syntax and structure of the `esk` language.

## Basic Structure

At its core, `esk` strings are composed of validator **symbols** and **arguments**.

```esk
symbol(arg1, arg2)
```

- **Symbol**: A short identifier that maps to a specific validator (e.g., `=` for `isEq`, `slen` for `stringLength`).
- **Arguments**: Parameters passed to the validator. They are typically enclosed in parentheses and separated by commas.

### Omitting Parentheses

For better readability, parentheses can be omitted in two cases:
1. **No-arg validators**: If a validator takes no arguments (e.g., `int`, `String`, `T`).
2. **Single-arg comparison operators**: For operators like `>`, `<`, `=`, `>=`, `<=`, `<>`, `~`, and `in` when they take a single simple value.

### Example

```esk
// Validates that a string has a length between 5 and 50
slen(5, 50) 

// Validates that a number is greater than 10 (compact comparison)
>10
```

If a validator takes no arguments, the parentheses can be omitted.

```esk
// Validates that the input is an integer
int 
```

## Comprehensive Examples

Here are some real-world use cases, ranging from simple to complex, demonstrating how `esk` strings map to their Dart equivalents.

### 1. Simple Age Verification

Validates that a provided value is an integer and represents a valid adult age (between 18 and 120).

**Eskema:**
```esk
int & >18 & <120
```

**Dart Equivalent:**
```dart
all([
  isType<int>(), // Or $isInt
  isGte(18),
  isLte(120),
]);
```

### 2. User Profile Validation

Validates a JSON map representing a user profile with strict requirements for the username and email, and relaxed rules for an optionally missing or nullable biography.

**Eskema:**
```esk
{
  username: String & slen(3, 20),
  email: String & s_mail(),
  bio: *?String & slen(0, 500)
}
```

**Dart Equivalent:**
```dart
eskema({
  'username': all([
    isType<String>(), 
    stringLength([isInRange(3, 20)]),
  ]),
  'email': all([
    isType<String>(), 
    isEmail(),
  ]),
  'bio': all([
    isType<String>(), 
    stringLength([isInRange(0, 500)]),
  ]).optional().nullable(),
});
```

### 3. E-commerce Product Payload

A complex, nested schema validating an incoming e-commerce product payload. It involves nested maps, string pattern matching, and specific value constraints.

**Eskema:**
```esk
{
  id: String & s~'PROD-',
  price: double & >0.0,
  category: String & in['electronics', 'books', 'clothing'],
  metadata: *{
    weight: ?double,
    isFragile: bool
  }
}
```

**Dart Equivalent:**
```dart
eskema({
  'id': all([isType<String>(), stringContains('PROD-')]),
  'price': all([isType<double>(), isGt(0.0)]),
  'category': all([
    isType<String>(),
    isOneOf(['electronics', 'books', 'clothing']),
  ]),
  'metadata': eskema({
    'weight': isType<double>().nullable(),
    'isFragile': isType<bool>(),
  }).optional(),
});
```

### 4. Advanced System Configuration

An example leveraging custom validators, grouped logic with OR (`|`), and list containment checks.

**Eskema:**
```esk
{
  isActive: bool & T,
  accessLevel: @role_level() | =0,
  tags: List & ~'verified'
}
```

**Dart Equivalent:**
```dart
eskema({
  'isActive': all([isType<bool>(), isTrue()]),
  'accessLevel': any([
    RoleLevelValidator(), // Custom Validator mapped to @role_level
    isEq(0),
  ]),
  'tags': all([isType<List>(), contains('verified')]),
});
```

The decoder will look for a factory function mapped to `is_premium_user` to instantiate the validator.

---

**See Also**: Learn how to write the code that parses these strings in the [Encoding and Serialization](./Encoding-and-Serialization) guide.
