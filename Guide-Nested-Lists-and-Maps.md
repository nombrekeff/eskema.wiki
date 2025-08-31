# Nested Lists & Maps

Validate arbitrarily nested JSON-like data (maps/lists) while keeping error paths precise and performance predictable.

## Core Tools

- `eskema({...})` / builder `.map().schema({...})` for map layers.
- `listEach(validator)` / builder `.list().each(...)` for homogeneous lists.
- `pluckValue(key)` / transformers for focusing into a nested value mid-chain.
- Combinators (e.g. `any`) for union-like structures.

## Example: Category Tree

```json
[
	{ "id": "10", "name": "Root", "children": [
		{ "id": "11", "name": "Sub", "children": [] }
	]}
]
```

### Builder
```dart
Validator nodeValidator(); // forward ref via closure trick

late final Validator _node;
_node = v().map().schema({
	'id': v().string().toIntStrict().gt(0).build(),
	'name': v().string().trim().lengthMin(1).lengthMax(80).build(),
	'children': v().list().each(() => _node).optional().build(), // lazy factory pattern
}).build();

final treeValidator = v().list().each(_node).build();
```

Because Dart evaluates the function passed to `each` lazily, you can reference `_node` after assignment (ensure ordering).

### Functional Style
```dart
late final IValidator node;
node = eskema({
	'id': isString() & toIntStrict() & isGt(0),
	'name': isString() & trimString() & stringLength(min: 1, max: 80),
	'children': (isList() & listEach(node)).optional(),
});

final treeFn = isList() & listEach(node);
```

## Heterogeneous Arrays (Tagged Union)

```json
[{"type":"text","value":"hello"},{"type":"image","url":"/a.png"}]
```

```dart
final textNode = eskema({
	'type': isEq('text'),
	'value': $isString & not($isStringEmpty),
});
final imageNode = eskema({
	'type': isEq('image'),
	'url': $isString & $isUrl,
});

final contentArray = isList() & listEach(any([textNode, imageNode]));
```

## Performance Considerations

- Prefer iterative breadth-first where possible for extremely deep trees to avoid deep recursion (though Dart typical stack depth is generous for most payload sizes).
- Short-circuit early: place cheap structural checks (`$isList`, `$isMap`) before heavy regex/length operations.
- Avoid allocating intermediate transformed structures; use transformers that operate in-stream.

## Large Collections

If you have very large lists (10k+ elements):

- Consider sampling or separate streaming validation stage.
- Provide a hard cap validator early (e.g. `listLength(max: 1000)`).

## Aggregating Cross-Node Constraints

Eskema focuses on local node validation. For constraints like "IDs must be unique across entire tree":

```dart
Result validateUniqueIds(List tree) {
	final base = treeValidator.validate(tree);
	if (!base.isValid) return base;
	final seen = <int>{};
	void walk(dynamic n) {
		if (n is Map) {
			final id = int.tryParse('${n['id']}');
			if (id != null && !seen.add(id)) {
				throw Exception('duplicate id: $id'); // or accumulate error objects
			}
			final children = n['children'];
			if (children is List) children.forEach(walk);
		} else if (n is List) {
			n.forEach(walk);
		}
	}
	walk(tree);
	return base; // or convert thrown dup into Result invalid
}
```

## Optional Deep Branches

Mark branch optional at the list/map field level rather than each nested field (`'children': ... optional()` above) to skip traversal entirely when absent.

## Debugging Failed Paths

Use `result.detailed()` to display full path chain; integrate with logging to highlight first failing node.

See also: [Structure Validators](./Structure-Validators.md), [Map & List Validators](./Map-and-List-Validators.md), [Combinators](./Combinators.md), [Performance Tips](./Performance-Tips.md).
