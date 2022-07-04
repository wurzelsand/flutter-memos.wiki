# Constraints

Ich erwarte ein 300x400 großes gelbes Rechteck und darin ein 100x100 großes rotes Quadrat.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(
    MaterialApp(
        home: Scaffold(
            body: Container(
                width: 300,
                height: 400,
                color: Colors.yellow,
                child: const ExampleWidget()))),
  );
}

class ExampleWidget extends StatelessWidget {
  const ExampleWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 100,
      height: 100,
      color: Colors.red,
    );
  }
}
```

Stattdessen:

<a><img src="images/constraints1.png" width=300></a>

Wie bekomme ich nun das gewünschte Ergebnis?

<a><img src="images/constraints2.png" width=300></a>

### Ausführung

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(
    MaterialApp(
        home: Scaffold(
            body: Container(
                width: 300,
                height: 400,
                color: Colors.yellow,
                child: const ExampleWidget()))),
  );
}

class ExampleWidget extends StatelessWidget {
  const ExampleWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Container(
        width: 100,
        height: 100,
        color: Colors.red,
      ),
    );
  }
}
```

### Bemerkungen

* Es gibt Parent-Widgets, wie z.B. `Scaffold` oder `Center`, die lassen ihr Child entscheiden, wie groß es ist. Andere Parent-Widgets, wie z.B. `Container`, zwingen ihr Child gleich groß wie sie selbst zu sein.