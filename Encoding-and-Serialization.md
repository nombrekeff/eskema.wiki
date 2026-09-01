# Encoding and Serialization

Eskema provides a powerful way to serialize your validation rules into different formats and deserialize them back into working validators. This allows you to define complex schemas as plain strings or structured data, perfect for storage, transmission, or dynamic rule generation.

## Serialization Architecture

Eskema's serialization system is built on a pluggable architecture with two core interfaces:

- **`ValidatorEncoder<T>`** — Converts an `IValidator` into a target format `T`.
- **`ValidatorDecoder<T>`** — Converts a source format `T` back into an `IValidator`.

Both rely on the **`ValidatorRegistry`** to map validator names to factory functions for reconstruction, and use a shared **symbol table** (`defaultNameToSymbol`) for compact representation.

### Built-in Serialization Formats

| Format             | Encoder         | Decoder         | Output Type | Best For                                 |
| ------------------ | --------------- | --------------- | ----------- | ---------------------------------------- |
| **Eskema (`esk`)** | `EskemaEncoder` | `EskemaDecoder` | `String`    | Human-readable config, compact storage   |
| **JSON**           | `JsonEncoder`   | `JsonDecoder`   | `String`    | APIs, databases, cross-platform exchange |

Both formats share the same symbol table and registry, ensuring consistency across formats.

## Use Cases

Why would you want to encode your validators?

- **Database Storage**: Store your validation rules directly in your database alongside other configuration data.
- **Network Transmission**: Send validation requirements from your backend to your frontend, ensuring both sides enforce the exact same rules without duplicating logic.
- **Dynamic Forms**: Build form builders where users can define validation rules visually, which are then saved as compact strings or JSON structures.
- **Declarative Schemas**: Write your schemas in JSON or YAML configuration files rather than hardcoding them in Dart.
- **Cross-platform exchange**: Share validation rules between different services or platforms using JSON.

## Eskema String Format (`esk`)

The Eskema string format is a compact, human-readable DSL. See the [Eskema Language Specification](./Eskema-Language-Specification) for the full syntax.

### `EskemaEncoder`: Serializing to a String

The `EskemaEncoder` class converts an `IValidator` to its corresponding `esk` string representation.

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';

void main() {
  // 1. Create a validator
  final validator = all([
    isString,
    stringContains('@'),
    stringLength(5, 50),
  ]).optional();

  // 2. Initialize the encoder
  final encoder = EskemaEncoder();

  // 3. Encode the validator
  final encodedString = encoder.encode(validator);

  print(encodedString); 
  // Output: *(String & s~('@') & slen(5, 50))
}
```

Eskema automatically maps built-in validators to short symbols to save space (e.g., `stringLength` becomes `slen`). You can learn more about these symbols in the [Eskema Language Specification](./Eskema-Language-Specification).

### `EskemaDecoder`: Deserializing from a String

The `EskemaDecoder` reads an `esk` string and constructs the corresponding `IValidator` tree.

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';

void main() {
  // 1. Have your encoded string
  final encodedString = "int & >=18 & <=99";

  // 2. Initialize the decoder
  final decoder = EskemaDecoder();

  // 3. Decode back into a validator
  final validator = decoder.decode(encodedString);

  // 4. Use it!
  final result = validator.execute(25);
  print(result.isValid); // true
}
```

## JSON Format

The JSON format encodes validators as JSON strings. `JsonEncoder` returns a JSON string directly, and `JsonDecoder` accepts a JSON string directly. See the full guide: **[JSON Encoding and Decoding](./JSON-Encoding-and-Decoding)**.

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';

void main() {
  final validator = all([isInt(), isGt(18)]);

  // Encode to JSON string
  final jsonString = const JsonEncoder().encode(validator);
  print(jsonString); // ["int","&",[">",18]]

  // Decode back from JSON string
  final decoded = const JsonDecoder().decode(jsonString);
  print(decoded.validate(25).isValid); // true
}
```

## Custom Symbols

Both encoders and decoders accept `customSymbols` to override default symbol mappings or add mappings for custom validators.

```dart
// Encoding with custom symbols
final encoder = EskemaEncoder(
  customSymbols: {
    'myCustomValidator': 'my_val',
    'stringLength': 'length', // Override default 'slen'
  },
);

// Decoding with custom symbols (reversed mapping)
final decoder = EskemaDecoder(
  customSymbols: {
    'my_val': 'myCustomValidator',
  },
);
```

The same pattern works for `JsonEncoder` and `JsonDecoder`.

## Handling Custom Validators

Custom validators (denoted by the `@` prefix, e.g., `@myValidator(10)`) require explicit factories during decoding:

```dart
final decoder = EskemaDecoder(
  customSymbols: {
    'my_val': 'myCustomValidator', 
  },
);

final validator = decoder.decode(
  '@myCustomValidator("test")', 
  customFactories: {
    'myCustomValidator': (args) => myCustomValidator(args[0]),
  },
);
```

> **Note:** Custom validators that are not provided in `customFactories` or registered in the `ValidatorRegistry` will behave as a dynamic validator wrapper.

## Error Handling

Both decoders throw `DecodeException` (a subclass of `FormatException`) when they encounter malformed input. The exception includes:

- **`type`** — The category of error (e.g., `unexpectedEndOfInput`, `invalidType`, `unknownCustomValidator`)
- **`message`** — A human-readable description
- **`source`** — The original input that caused the error

```dart
try {
  const EskemaDecoder().decode('slen(');
} on DecodeException catch (e) {
  print(e.type);    // DecodeExceptionType.missingClosingParenthesis
  print(e.message); // Expected )
}
```

---

**Next Steps:**
- Master the string syntax → [Eskema Language Specification](./Eskema-Language-Specification)
- Learn the full JSON format → [JSON Encoding and Decoding](./JSON-Encoding-and-Decoding)
