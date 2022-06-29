# Keyboard Shortcuts

## Shortcuts if focused

<a><img src="images/shortcuts-focus.png" width=500></a>

Ein Container soll im Focus stehen und dabei seine Farbe in Rot, Grün oder Blau ändern, wenn ich die Taste R, G oder B drücke.

### Ausführung

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
        home: Scaffold(
          body: ExampleWidget(),
        )
    );
  }
}

class ExampleWidget extends StatefulWidget {
  const ExampleWidget({super.key});

  @override
  State createState() => _ExampleWidgetState();
}

class FillRedIntent extends Intent { const FillRedIntent(); }
class FillGreenIntent extends Intent { const FillGreenIntent(); }
class FillBlueIntent extends Intent { const FillBlueIntent(); }

class _ExampleWidgetState extends State<ExampleWidget> {
  Color _color = Colors.transparent;

  void _fillWith(Color color) {
    setState(() => _color = color);
  }

  @override
  Widget build(BuildContext context) {
    return Shortcuts(
      shortcuts: const <ShortcutActivator, Intent>{
        SingleActivator(LogicalKeyboardKey.keyR): FillRedIntent(),
        SingleActivator(LogicalKeyboardKey.keyG): FillGreenIntent(),
        SingleActivator(LogicalKeyboardKey.keyB): FillBlueIntent(),
      },
      child: Actions(
        actions: <Type, Action<Intent>>{
          FillRedIntent: CallbackAction(onInvoke: (_) => _fillWith(Colors.red)),
          FillGreenIntent: CallbackAction(onInvoke: (_) => _fillWith(Colors.green)),
          FillBlueIntent: CallbackAction(onInvoke: (_) => _fillWith(Colors.blue)),
        },
        child: Focus(
          autofocus: true,
          child: Container(
            decoration: BoxDecoration(
              border: Border.all(),
              color: _color,
            ),
            width: 300,
            height: 100,
          )
        )
      )
    );
  }
}
```