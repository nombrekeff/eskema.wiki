# Examples Index

Curated entry points; mirror project `example/` folder and wiki scenario guides.

## Quick Links

- [Simple Form](./Example-Simple-Form)
- [Nested Structures](./Example-Nested-Structures)
- [Validating JSON/API Payloads](./Guide-Validating-JSON-API-Payloads)
- [Reusable Schema Modules](./Guide-Reusable-Schema-Modules)
- [Nested Lists & Maps](./Guide-Nested-Lists-and-Maps)
- [Flutter Forms](./Guide-Flutter-Forms)
- [i18n Messages](./Guide-I18n-Messages)

## Patterns Cheat Sheet

| Goal            | Example                                                      |
| --------------- | ------------------------------------------------------------ |
| Trim + email    | `v().string().trim().toLowerCase().email().build()`          |
| Int from string | `v().string().toIntStrict().gte(0).build()`                  |
| Nested object   | `v().map().schema({...}).build()`                            |
| Optional field  | `...optional().lengthMin(2)`                                 |
| List of strings | `v().list().each(v().string().lengthMin(1).build()).build()` |
| Map pluck value | `v().map().pluckValue('id').toIntStrict().gt(0).build()`     |

## Example: Complex Builder

```dart
final articleValidator = v().map().schema({
	'id': v().string().toIntStrict().gt(0).build(),
	'title': v().string().trim().lengthMin(5).lengthMax(120).build(),
	'tags': v().list().each(v().string().lengthMin(1).build()).lengthMax(10).optional().build(),
	'publishedAt': v().string().toDateTime().inPast().optional().build(),
}).build();
```

## Next

Browse category references: [Validators Overview](./Validators), [Transformers](./Transformers), or deep dive [Builder API](./Builder-API).
