# Installation

Get Eskema into your project and pick an import style. Then jump to [Getting Started](./Getting-Started.md).

---

## Add Dependency

In `pubspec.yaml`:

```yaml
dependencies:
	eskema: ^0.x.x
```

Then:

```bash
dart pub get
```

## Import

Single umbrella import re‑exports validators, transformers, builder:

```dart
import 'package:eskema/eskema.dart';
```

For selective / tree-shaking clarity you can import specific pieces (optional):

```dart
import 'package:eskema/validators.dart';
import 'package:eskema/transformers.dart';
import 'package:eskema/builder.dart';
```

## Null Safety & SDK

Eskema targets stable Dart SDK with sound null safety. Ensure your project is opted in.

## Updating

Check CHANGELOG; minor releases preserve semantic guarantees; validate custom code if using internal APIs.

## Next Steps

- [Core Concepts](./Core-Concepts.md)
- [Validators Overview](./Validators.md)
- [Transformers](./Transformers.md)
