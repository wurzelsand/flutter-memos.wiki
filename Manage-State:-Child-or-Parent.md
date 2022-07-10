# Manage State: Child or Parent

<a><img src="images/manage-state.png" width=300></a>

### Ausführung

Widget manages its own state:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: Scaffold(body: ExampleWidget())));
}

class ExampleWidget extends StatelessWidget {
  const ExampleWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return const ExampleButton();
  }
}

class ExampleButton extends StatefulWidget {
  const ExampleButton({super.key});

  @override
  State<StatefulWidget> createState() {
    return _ExampleButtonState();
  }
}

class _ExampleButtonState extends State<ExampleButton> {
  bool _active = false;

  void _handleButtonChange(bool newValue) {
    setState(() {
      _active = newValue;
    });
  }

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
        onPressed: () => {_handleButtonChange(!_active)},
        child: Text(_active ? 'active' : 'inactive'));
  }
}
```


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

<a><img src="images/manage-state-hover.png" width=300></a>
