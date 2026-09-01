# JSON Encoding and Decoding

Eskema provides a JSON-based serialization format alongside the compact [Eskema string format](./Eskema-Language-Specification). The `JsonEncoder` converts validators directly to JSON strings, and the `JsonDecoder` accepts JSON strings and reconstructs the validators. This makes it ideal for storing validation rules in databases, transmitting them over REST/GraphQL APIs, or embedding them in JSON/YAML configuration files.

## Import

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';
```

## JSON Format Rules

The JSON format uses three structures to represent validators:

| JSON Type                  | Meaning                 | Example                                               |
| -------------------------- | ----------------------- | ----------------------------------------------------- |
| **List** (single-element)  | No-argument validator   | `["T"]` → `isTrue()`                                  |
| **List** (multi-element)   | Parameterized validator | `[">", 18]` → `isGt(18)`                              |
| **List** (with infix `&`/` | `)                      | Logical combination                                   | `["int", "&", [">",0]]` → `all([isInt(), isGt(0)])` |
| **Map**                    | Map/field validator     | `{"name": "String"}` → `eskema({'name': isString()})` |

### Symbols

The same short symbol table used by the Eskema string format is reused here. Some common mappings:

| Symbol        | Validator        | Symbol | Validator          |
| ------------- | ---------------- | ------ | ------------------ |
| *(bare name)* | `isType<T>()`    | `=`    | `isEq()`           |
| `>`           | `isGt()`         | `>=`   | `isGte()`          |
| `<`           | `isLt()`         | `<=`   | `isLte()`          |
| `&`           | `all()`          | `\|`   | `any()`            |
| `T`           | `isTrue()`       | `F`    | `isFalse()`        |
| `slen`        | `stringLength()` | `s~`   | `stringContains()` |
| `s_mail`      | `isEmail()`      | `~`    | `contains()`       |
| `in`          | `isOneOf()`      | `!`    | `not()`            |

See the [Eskema Language Specification](./Eskema-Language-Specification) for the complete symbol table.

### String Literals

String argument values are wrapped in single quotes to distinguish them from validator symbols:

```
["=", "'hello'"]   ← string argument "hello"
["=", 42]          ← numeric argument 42
"String"               ← type name (bare string)
```

### Field Modifiers

Optional (`*`) and nullable (`?`) modifiers are encoded as a prefix wrapper list:

```json
["?", [">", 0]]        // nullable: isGt(0).nullable()
["*", "String"]        // optional: isString().optional()
["?*", [">", 0]]       // both: isGt(0).nullable().optional()
```

### Custom Validators

Custom validators use the `@` prefix:

```json
["@myValidator", 1, "'arg'"]  // → myValidator(1, "arg")
```

## `JsonEncoder`: Encoding to JSON Strings

The `JsonEncoder` converts an `IValidator` directly into a JSON string.

### Basic Example

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';

void main() {
  final encoder = const JsonEncoder();

  // Simple validator → JSON string
  final simple = isGt(18);
  print(encoder.encode(simple));
  // Output: [">",18]

  // Combined validators → JSON string
  final combined = all([isInt(), isGt(0), isLt(100)]);
  print(encoder.encode(combined));
  // Output: ["int","&",[">",0],"&",["<",100]]

  // Map/schema validators → JSON string
  final schema = eskema({
    'name': isString(),
    'age': all([isInt(), isGt(0)]),
  });
  print(encoder.encode(schema));
  // Output: {"name":"String","age":["int","&",[">",0]]}
}
```

### Encoding with Field Modifiers

```dart
void main() {
  final encoder = const JsonEncoder();

  // Optional and nullable fields are wrapped with prefix lists
  final schema = eskema({
    'nickname': isString().optional(),  // ["*", "String"]
    'bio': isString().nullable(),      // ["?", "String"]
    'avatar': isString().optional().nullable(), // ["?*", "String"]
  });

  print(encoder.encode(schema));
}
```

### Encoding Logical Operators

AND (`all`) and OR (`any`) combinations use infix style for readability:

```dart
void main() {
  final encoder = const JsonEncoder();

  // AND: elements separated by "&"
  final andVal = all([isTrue(), isGt(5), isLt(10)]);
  print(encoder.encode(andVal));
  // [["T"],"&",[">",5],"&",["<",10]]

  // OR: elements separated by "|"
  final orVal = any([isEq('A'), isEq('B')]);
  print(encoder.encode(orVal));
  // [["=","'A'"],"|",["=","'B'"]]
}
```

## `JsonDecoder`: Decoding from JSON Strings

The `JsonDecoder` takes a JSON string and reconstructs the corresponding `IValidator`.

### Basic Example

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';

void main() {
  final decoder = const JsonDecoder();

  // Decode a simple validator from a JSON string
  final val = decoder.decode('[">", 10]');
  print(val.validate(11).isValid); // true
  print(val.validate(10).isValid); // false

  // Decode from a JSON string
  final rangeVal = decoder.decode('[[">",0],"&",["<",100]]');
  print(rangeVal.validate(50).isValid);  // true
  print(rangeVal.validate(100).isValid); // false
}
```

### Decoding Maps (Schemas)

```dart
void main() {
  final decoder = const JsonDecoder();

  final schema = decoder.decode('{"age": [">", 0], "name": ["String", "&", ["~", "\'B\'"]]}');

  print(schema.validate({'age': 10, 'name': 'Bob'}).isValid);   // true
  print(schema.validate({'age': 0, 'name': 'Bob'}).isValid);    // false
  print(schema.validate({'age': 10, 'name': 'Alice'}).isValid); // false
}
```

### Decoding with Modifiers

```dart
void main() {
  final decoder = const JsonDecoder();

  // Nullable field
  final schema = decoder.decode('{"age": ["?", [">", 0]]}');

  print(schema.validate({'age': 5}).isValid);    // true
  print(schema.validate({'age': null}).isValid);  // true
  print(schema.validate({'age': 0}).isValid);     // false
}
```

### Decoding Custom Validators

Custom validators (prefixed with `@`) require explicit factory functions:

```dart
void main() {
  final decoder = const JsonDecoder();

  final val = decoder.decode(
    '["@myCustom", 1, 2]',
    customFactories: {
      'myCustom': (args) => MyCustomValidator(args),
    },
  );

  print(val.validate('anything').isValid); // depends on MyCustomValidator
}
```

## Roundtrip: Encode → Decode

The JSON format supports full roundtrip encoding and decoding. A validator encoded with `JsonEncoder` produces a JSON string that can be decoded back with `JsonDecoder`:

```dart
void main() {
  // Original validator
  final original = all([isGt(0), isLt(100)]);

  // Encode to JSON string
  final jsonString = const JsonEncoder().encode(original);
  print(jsonString); // [[">",0],"&",["<",100]]

  // Decode back from JSON string
  final decoded = const JsonDecoder().decode(jsonString);

  // Works identically
  print(decoded.validate(50).isValid);  // true
  print(decoded.validate(0).isValid);   // false
  print(decoded.validate(100).isValid); // false
}
```

### Roundtrip with Maps and Modifiers

```dart
void main() {
  final schema = eskema({
    'age': isGt(0).nullable(),
  });

  final jsonString = const JsonEncoder().encode(schema);
  // {"age":["?",[">",0]]}

  final decoded = const JsonDecoder().decode(jsonString);

  print(decoded.validate({'age': 5}).isValid);   // true
  print(decoded.validate({'age': null}).isValid); // true
  print(decoded.validate({'age': 0}).isValid);    // false
}
```

## Full Working Example

A complete example demonstrating JSON serialization for a user profile schema:

```dart
import 'package:eskema/eskema.dart';
import 'package:eskema/serialization.dart';

void main() {
  // ── Build a schema in code ──
  final userSchema = eskema({
    'username': all([isString(), stringContains('_')]),
    'email': all([isString(), isEmail()]),
    'age': all([isInt(), isGte(18), isLte(120)]),
  });

  // ── Encode to JSON string ──
  final encoder = const JsonEncoder();
  final jsonString = encoder.encode(userSchema);
  print('Encoded: $jsonString');
  // {"username":["String","&",["s~","'_'"]],"email":["String","&",["s_mail"]],"age":["int","&",[">=",18],"&",["<=",120]]}

  // ── Decode from JSON string (e.g. received from API) ──
  final decoder = const JsonDecoder();
  final restored = decoder.decode(jsonString);

  // ── Validate data ──
  final validData = {'username': 'john_doe', 'email': 'john@example.com', 'age': 25};
  final invalidData = {'username': 'john', 'email': 'not-email', 'age': 12};

  print(restored.validate(validData).isValid);   // true
  print(restored.validate(invalidData).isValid);  // false
}
```

## Error Handling

The `JsonDecoder` throws `DecodeException` when it encounters malformed input:

```dart
import 'package:eskema/serialization.dart';

void main() {
  try {
    const JsonDecoder().decode('12345'); // not a valid JSON structure
  } on DecodeException catch (e) {
    print(e.type);    // DecodeExceptionType.invalidType
    print(e.message); // Invalid type: expected String, List, or Map
  }

  try {
    const JsonDecoder().decode('[]'); // empty list
  } on DecodeException catch (e) {
    print(e.type);    // DecodeExceptionType.unexpectedEndOfInput
    print(e.message); // Unexpected end of input
  }

  try {
    const JsonDecoder().decode('["@unknown"]'); // unregistered custom
  } on DecodeException catch (e) {
    print(e.type);    // DecodeExceptionType.unknownCustomValidator
    print(e.message); // Unknown custom validator: @unknown
  }
}
```

## Comparison: Eskema String vs JSON

| Feature            | Eskema String (`esk`)             | JSON                              |
| ------------------ | --------------------------------- | --------------------------------- |
| **Readability**    | Very compact, DSL-like            | Verbose but universally parseable |
| **Tooling**        | Requires Eskema parser            | Works with any JSON library       |
| **Storage**        | Single string column              | JSON/JSONB column                 |
| **Cross-platform** | Dart-specific                     | Language-agnostic                 |
| **Best for**       | Config files, logs, human editing | APIs, databases, interop          |

Both formats produce functionally identical validators and can be freely mixed in the same application.

---

**See Also:**
- [Encoding and Serialization](./Encoding-and-Serialization) — Overview of all serialization formats
- [Eskema Language Specification](./Eskema-Language-Specification) — Full syntax of the `esk` string format
