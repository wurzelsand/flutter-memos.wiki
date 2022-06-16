# Button und Counter

Vervollständige die Klassen und die `main`-Funktion:

```dart
import 'package:flutter/material.dart';

class CounterDisplay extends StatelessWidget {
  // Ein Widget, das eine Zahl besitzt und diese anzeigt.
}

class CounterIncrementor extends StatelessWidget {
  // Ein Widget, das aus einem `ElevatedButton` besteht.
}

class Counter extends StatefulWidget {
  // Ein Widget, das ein `_CounterState`-Objekt bildet.
}

class _CounterState extends State<Counter> {

}

void main() {

}
```

## Ausführung

```dart
import 'package:flutter/material.dart';

class CounterDisplay extends StatelessWidget {
  const CounterDisplay({required this.count, super.key});

  final int count;

  @override
  Widget build(BuildContext context) {
    return Text('Count: $count');
  }
}

class CounterIncrementer extends StatelessWidget {
  const CounterIncrementer({required this.onPressed, super.key});

  final VoidCallback onPressed;

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed,
      child: const Text('Increment'),
    );
  }
}

class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State createState() {
    return _CounterState();
  }
}

class _CounterState extends State<Counter> {
  int _counter = 0;

  void _increment() {
    setState(() {
      ++_counter;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        CounterIncrementer(onPressed: _increment),
        const SizedBox(width: 16.0),
        CounterDisplay(count: _counter,),
      ],
    );
  }
}

void main() {
  runApp(
    const MaterialApp(
      title: 'Counter',
      home: Scaffold(
        body: Center(
          child: Counter(),
        ),
      ),
    ),
  );
}
```