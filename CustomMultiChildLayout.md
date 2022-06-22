# CustomMultiChildLayout

<a><img src="images/on-top-of-each-other.png" width=400></a>

<a><img src="images/side-by-side.png" width=400></a>

`CustomMultiChildLayout` soll aus zwei *Children* bestehen, aus einem roten und einem grünen Rechteck. Das *Delegate* soll sich um das Layout kümmern: Die beiden Rechtecke sollen übereinander stehen, wenn der vorhandene Platz für die Rechtecke höher als breit ist. Ansonsten sollen sie nebeneinander stehen.

## Ausführung

```dart
import 'package:flutter/material.dart';

void main() => runApp(const ExampleApp());

class ExampleApp extends StatelessWidget {
  const ExampleApp({super.key});

  @override
  Widget build(BuildContext context) => const MaterialApp(
        home: Scaffold(
          body: ExampleWidget(),
        ),
      );
}

class ExampleWidget extends StatelessWidget {
  const ExampleWidget({super.key});

  @override
  Widget build(BuildContext context) => CustomMultiChildLayout(
        delegate: _TwoChildrenLayoutDelegate(ids: [1, 2]),
        children: [
          LayoutId(
            id: 1,
            child: Container(color: Colors.red, ),
          ),
          LayoutId(
            id: 2,
            child: Container(color: Colors.green, ),
          ),
        ],
      );
}

class _TwoChildrenLayoutDelegate extends MultiChildLayoutDelegate {
  _TwoChildrenLayoutDelegate({required this.ids}) {
    assert(ids.length == 2);
  }

  final List<int> ids;

  @override
  void performLayout(Size size) {
    final useVerticalLayout = size.height > size.width;
    for (final id in ids) {
      final childSize = useVerticalLayout
          ? layoutChild(id,
              BoxConstraints(maxWidth: size.width, maxHeight: size.height / 2))
          : layoutChild(id,
              BoxConstraints(maxWidth: size.width / 2, maxHeight: size.height));
      Offset childPosition = Offset.zero;
      for (final id in ids) {
        positionChild(id, childPosition);
        if (useVerticalLayout) {
          childPosition += Offset(0, childSize.height);
        } else {
          childPosition += Offset(childSize.width, 0);
        }
      }
    }
  }

  @override
  bool shouldRelayout(MultiChildLayoutDelegate oldDelegate) => false; // #1
}
```

### Anmerkungen

1. Damit ein `performLayout` auch dann ausgeführt wird, wenn sich das *Delegate* ändert. Hier würde man die Felder des neuen und alten *Delegates* vergleichen. Wenn sich dabei ein Unterschied ergibt, könnte ich hier `true` zurück geben.

* Die entscheidenen Methoden des `MultiChildLayoutDelegate` sind `layoutChild` (für die Größe) und `positionChild` (für die Position).

