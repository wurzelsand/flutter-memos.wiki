# Manage State: Child or Parent

<a><img src="images/manage-state.png" width=300></a>

### Ausführung


Parent manages state of Widget:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: Scaffold(body: ExampleWidget())));
}

class ExampleWidget extends StatefulWidget {
  const ExampleWidget({super.key});

  @override
  State<StatefulWidget> createState() {
    return _ExampleWidgetState();
  }
}

class _ExampleWidgetState extends State<ExampleWidget> {
  bool _buttonActive = false;

  void _handleButtonChanged(bool newValue) {
    setState(() {
      _buttonActive = newValue;
    });
  }

  @override
  Widget build(BuildContext context) {
    return ExampleButton(
      active: _buttonActive, onChanged: _handleButtonChanged);
  }
}

class ExampleButton extends StatelessWidget {
  const ExampleButton(
      {super.key, this.active = false, required this.onChanged});

  final bool active;
  final ValueChanged<bool> onChanged;

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
        onPressed: () => {onChanged(!active)},
        child: Text(active ? 'active' : 'inactive'));
  }
}
```
