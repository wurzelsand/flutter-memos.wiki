# Navigation

## Push und Pop von `MaterialPageRoute`

<a><img src='images/navigator1-push-pop.png' width=300></a>

Vom Homescreen über ein Button ein Popup-Window öffnen.

### Ausführung

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyNavigationApp());
}

class MyNavigationApp extends StatelessWidget {
  const MyNavigationApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: MyHomeScreen());
  }
}

class MyHomeScreen extends StatelessWidget {
  const MyHomeScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('MyHomeScreen')),
      body: Center(
        child: TextButton(
            onPressed: () => Navigator.push(
                  context,
                  MaterialPageRoute(
                      builder: (context) => const MyDetailScreen()),
                ),
            child: const Text('Open Popup-Window')),
      ),
    );
  }
}

class MyDetailScreen extends StatelessWidget {
  const MyDetailScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('MyDetailScreen')),
      body: Center(
        child: TextButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Close Popup-Window'),
        ),
      ),
    );
  }
}
```

## `pushNamed`

### Ausführung

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyNavigationApp());
}

class MyNavigationApp extends StatelessWidget {
  const MyNavigationApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      routes: {
        '/': (ctx) => const MyHomeScreen(),
        '/details': (ctx) => const MyDetailScreen(),
      },
    );
  }
}

class MyHomeScreen extends StatelessWidget {
  const MyHomeScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('MyHomeScreen')),
      body: Center(
        child: TextButton(
            onPressed: () => Navigator.pushNamed(
                  context,
                  '/details',
                ),
            child: const Text('Open Popup-Window')),
      ),
    );
  }
}

class MyDetailScreen extends StatelessWidget {
  const MyDetailScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('MyDetailScreen')),
      body: Center(
        child: TextButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Close Popup-Window'),
        ),
      ),
    );
  }
}
```