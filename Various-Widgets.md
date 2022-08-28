# Various Widgets

## LayoutBuilder

A widget should be built differently, depending on the space available to it. For example, a widget could display image and text if there is enough space. And if the space is not enough, it could display only the image instead.

Here I build a LayoutBuilder that shows the maximum space available to it as a red rectangle. A green rectangle above it represents how big it should be at least.

<a><img src="images/layout-builder-red-green.png" width=300></a>

The red rectangle is 300x400, the green one 100x200.

### Implementation

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const TestApp());
}

class TestApp extends StatelessWidget {
  const TestApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
        home: Center(
            child: Container(
      constraints: const BoxConstraints(
          minWidth: 100, minHeight: 200, maxWidth: 300, maxHeight: 400),
      child: LayoutBuilder(builder: (context, constraints) {
        return Stack(
          children: [
            Container(
                color: Colors.red,
                width: constraints.maxWidth,
                height: constraints.maxHeight),
            Container(
                color: Colors.green,
                width: constraints.minWidth,
                height: constraints.minHeight)
          ],
        );
      }),
    )));
  }
}
```