# Nested Structures Example

Validating a blog post payload with nested author object, tag list, and optional metadata map.

## Shape

```json
{
	"id": "42",
	"title": "Intro to Eskema",
	"author": { "id": "7", "name": "Alice" },
	"tags": ["dart", "validation"],
	"meta": { "readTime": "5", "featured": "true" }
}
```

## Builder Schema

```dart
final authorValidator = v().map().schema({
	'id': v().string().toIntStrict().gt(0).build(),
	'name': v().string().trim().lengthMin(2).build(),
}).build();

final postValidator = v().map().schema({
	'id': v().string().toIntStrict().gt(0).build(),
	'title': v().string().trim().lengthMin(5).lengthMax(140).build(),
	'author': authorValidator,
	'tags': v().list().each(v().string().lengthMin(1).build()).lengthMax(15).optional().build(),
	'meta': v().map().schema({
		'readTime': v().string().toIntStrict().gte(1).optional().build(),
		'featured': v().string().toBoolLenient().optional().build(),
	}).optional().build(),
}).build();
```

## Plucking Nested Value

```dart
final authorIdValidator = v().map().pluckValue('author').map().build();
```

## Functional Style Variant

```dart
final authorFn = eskema({
	'id': isString() & toIntStrict() & isGt(0),
	'name': isString() & trimString() & stringLength(min: 2),
});

final postFn = eskema({
	'id': isString() & toIntStrict() & isGt(0),
	'title': isString() & trimString() & stringLength(min: 5, max: 140),
	'author': authorFn,
	'tags': (isList() & listEach(isString() & stringLength(min: 1)) & listLength(max: 15)).optional(),
	'meta': eskema({
		'readTime': (isString() & toIntStrict() & isGte(1)).optional(),
		'featured': (isString() & toBoolLenient()).optional(),
	}).optional(),
});
```

## Error Paths

Failures include path info like `author.name` or `meta.readTime` to localize issues—use `.detailed()` for formatted output.

See also: [Guide: Nested Lists & Maps](./Guide-Nested-Lists-and-Maps.md), [Structure Validators](./Structure-Validators.md), [Map & List Validators](./Map-and-List-Validators.md), [Transformers](./Transformers.md).
