# Constraints

Ich erwarte ein 300x400 großes gelbes Rechteck und darin ein 100x100 großes rotes Quadrat:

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

* Es gibt Parent-Widgets, wie z.B. `Scaffold`, `Align` oder `Center`, die lassen ihr Child entscheiden, wie groß es (das Child) ist. Andere Parent-Widgets, wie z.B. `Container`, zwingen ihre Childs gleich groß wie sie selbst zu sein.

## ConstrainedBox

Ich erwarte nun ein 10x50 großes rotes Rechteck auf einem 300x400 großem gelben Rechteck:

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
    return ConstrainedBox(
      constraints: const BoxConstraints(maxWidth: 10, maxHeight: 50),
      child: Container(
        width: 100,
        height: 100,
        color: Colors.red,
      ),
    );
  }
}
```

Stattdessen:

<a><img src="images/constraints1.png" width=300></a>

### Bemerkungen

Die `ConstrainedBox` schränkt nur die Größe seines Childs ein. Hier werden `ConstrainedBox` und `Container` kombiniert zu

```dart
Container(
  width: 10,
  height: 50,
  color: Colors.red,
)
```

Sein Parent - ein `Container` - erlaubt die Größe aber nicht, sondern erzwingt den kombinierten `Container` gleich groß wie es selbst zu sein (300x400). `ConstrainedBox` scheint also weder sein Child zu einer bestimmten Größe zu zwingen, noch scheint es sein Child seine Größe selbst bestimmen zu lassen. Es ist eher eine Art "Kombinations-Parent", der nur die Parameter seines Childs verändert und sein eigenes Parent an sein Child vererbt. Die Lösung für dieses Problem könnte z.B. so aussehen:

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
    return Align(
      alignment: Alignment.bottomCenter,
      child: ConstrainedBox(
        constraints: const BoxConstraints(maxWidth: 10, maxHeight: 50),
        child: Container(
          width: 100,
          height: 100,
          color: Colors.red,
        ),
      ),
    );
  }
}
```

<a><img src="images/constraints3.png" width=300></a>
