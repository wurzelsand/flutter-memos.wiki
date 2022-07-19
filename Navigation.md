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

## `onGenerateRoute`

Für eine Web-App soll es auch möglich sein, die Adresse einer Seite direkt einzugeben.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyNavigationApp());
}

class MyNavigationApp extends StatelessWidget {
  const MyNavigationApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(onGenerateRoute: (settings) {
      if (settings.name == '/') {
        return MaterialPageRoute(builder: (ctx) => const MyHomeScreen());
      }
      
      if (settings.name != null) {
        final settingsName = settings.name!;
        Uri uri = Uri.parse(settingsName);
        if (uri.pathSegments.length == 2 && uri.pathSegments.first == 'details') {
          final id = uri.pathSegments[1];
          return MaterialPageRoute(builder: (ctx) => MyDetailScreen(id: id));
        }
      }

      return MaterialPageRoute(builder: (ctx) => const MyUnknownScreen());
    });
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
                  '/details/1',
                ),
            child: const Text('Open Popup-Window')),
      ),
    );
  }
}

class MyDetailScreen extends StatelessWidget {
  const MyDetailScreen({Key? key, required this.id}) : super(key: key);

  final String id;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('MyDetailScreen/$id')),
      body: Center(
        child: TextButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Close Popup-Window'),
        ),
      ),
    );
  }
}

class MyUnknownScreen extends StatelessWidget {
  const MyUnknownScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('MyUnknownScreen')),
      body:
          Center(child: TextButton(onPressed: () => Navigator.pop(context), child: const Text('Close Unknown Screen'))),
    );
  }
}
```

## Navigator 2.0

### Anmerkungen

* Ich erzeuge die `MaterialApp` mit dessen *named Constructor* `.route`: Ich übergebe ihm ein `RouteInformationParser` und ein `RouterDelegate`.

* Ich benötige außerdem einen frei definierbaren Datentyp für sogenannte *Configuration*-Objekte, um Informationen zwischen den Seiten auszutauschen.

* `RouterInformationParser`:
  
  * `parseRouteInformation` liest die Adressleiste des Browsers aus und gibt dem System das entsprechende *Configuration*-Objekt zurück.

  * `restoreRouteInformation` erhält ein *Configuration*-Objekt und gibt dem Browser Informationen für dessen Adressleiste zurück.

* `RouterDelegate`:

  * `setNewRoutePath` erhält ein *Configuration*-Objekt und konfiguriert damit seine Variablen um damit die passende Seite aufzubauen.

  * `build` baut die Seite entsprechend seiner Variablen auf.

  * `currentConfiguration` gibt entsprechend seiner Variablen ein *Configuration*-Objekt zurück.

  * `navigatorKey` wird einmal zu Beginn erstellt und wird vom `Navigator`-Objekt der `build`-Funktion benötigt.