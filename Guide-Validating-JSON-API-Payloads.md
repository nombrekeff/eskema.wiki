# Validating JSON API Payloads

Walk-through: ingest raw JSON, decode, normalize, validate, map to domain.

## 1. Decode JSON

```dart
final decoded = jsonDecode(body) as Map<String,dynamic>;
```

## 2. Build Schema

```dart
final createUser = v().map().schema({
	'id': v().string().toIntStrict().gt(0).build(),
	'email': v().string().trim().toLowerCase().email().build(),
	'age': v().string().toIntStrict().gte(13).optional().build(),
	'roles': v().list().each(v().string().trim().build()).optional().build(),
}).build();
```

## 3. Validate

```dart
final result = createUser.validate(decoded);
if (!result.isValid) {
	return Response(400, body: result.detailed());
}
```

## 4. Extract Normalized Values

Use `result.value` (ids parsed, email lowercased) for persistence / business logic.

## 5. Partial Updates

Use a separate PATCH schema (see [Handling Partial Updates](./Guide-Partial-Updates-PATCH.md)).

## 6. Error Formatting

Map `expectations` to structured API error JSON: `[{path, code, message}]`.

See also: [Transformers](./Transformers.md), [Nested Lists & Maps](./Guide-Nested-Lists-and-Maps.md), [Performance Tips](./Performance-Tips.md).
