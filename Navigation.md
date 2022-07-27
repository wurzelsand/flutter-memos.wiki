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

Die App soll sich genauso verhalten, wie das letzte der obigen Beispiele. Die Adressleiste des Browsers soll aber richtig reagieren und über die Buttons des Browserverlaufs soll es möglich sein Schritte vor- und zurückzugehen.

### Ausführung

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyNavigationApp());
}

class MyNavigationApp extends StatelessWidget {
  MyNavigationApp({Key? key}) : super(key: key);

  final myRouteInformationParser = const MyRouteInformationParser();
  final myRouterDelegate = MyRouterDelegate();

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'My Navigation App',
      routeInformationParser: myRouteInformationParser,
      routerDelegate: myRouterDelegate,
    );
  }
}

enum BrowserPage { home, details, unknown }

class MyConfiguration {
  const MyConfiguration.home()
      : page = BrowserPage.home,
        id = null;

  const MyConfiguration.unknown()
      : page = BrowserPage.unknown,
        id = null;

  MyConfiguration.detail({required this.id}) : page = BrowserPage.details;

  final int? id;
  final BrowserPage? page;
}

class MyRouteInformationParser extends RouteInformationParser<MyConfiguration> {
  const MyRouteInformationParser() : super();

  @override
  RouteInformation? restoreRouteInformation(MyConfiguration configuration) {
    if (configuration.page == BrowserPage.home) {
      return const RouteInformation(location: '/');
    }

    if (configuration.page == BrowserPage.details) {
      return RouteInformation(location: '/details/${configuration.id}');
    }

    if (configuration.page == BrowserPage.unknown) {
      return const RouteInformation(location: '/404');
    }

    return null;
  }

  @override
  Future<MyConfiguration> parseRouteInformation(
      RouteInformation routeInformation) async {
    if (routeInformation.location != null) {
      final location = routeInformation.location!;
      final uri = Uri.parse(location);

      if (uri.pathSegments.isEmpty) {
        return const MyConfiguration.home();
      }

      if (uri.pathSegments.length == 2 && uri.pathSegments.first == 'details') {
        final secondSegment = uri.pathSegments[1];
        final id = int.tryParse(secondSegment);
        if (id != null) {
          return MyConfiguration.detail(id: id);
        }
      }
    }

    return const MyConfiguration.unknown();
  }
}

class MyRouterDelegate extends RouterDelegate<MyConfiguration>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin {
  @override
  MyConfiguration currentConfiguration = const MyConfiguration.home();

  @override
  GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();

  @override
  Future<void> setNewRoutePath(MyConfiguration configuration) async {
    currentConfiguration = configuration; // #1
  }

  @override
  Widget build(BuildContext context) {
    return Navigator(
      key: navigatorKey,
      pages: [
        MaterialPage(
            key: const ValueKey('home'),
            child: MyHomeScreen(onPressed: openDialog)),
        if (currentConfiguration.page == BrowserPage.details &&
            currentConfiguration.id != null)
          MaterialPage(
              key: const ValueKey('details'),
              child: MyDetailScreen(id: '${currentConfiguration.id}'))
        else if (currentConfiguration.page == BrowserPage.unknown)
          const MaterialPage(
              key: ValueKey('unknown'), child: MyUnknownScreen()),
      ],
      onPopPage: (route, result) {
        if (!route.didPop(result)) {
          return false;
        }

        currentConfiguration = const MyConfiguration.home();
        notifyListeners(); // #2
        return true;
      },
    );
  }

  void openDialog() {
    currentConfiguration = MyConfiguration.detail(id: 1);
    notifyListeners();
  }
}

class MyHomeScreen extends StatelessWidget {
  const MyHomeScreen({Key? key, required this.onPressed}) : super(key: key);
  final VoidCallback onPressed;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('MyHomeScreen')),
      body: Center(
        child: TextButton(
            onPressed: onPressed, child: const Text('Open Popup-Window')),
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
        body: Center(
            child: TextButton(
                onPressed: () => Navigator.pop(context),
                child: const Text('Close Unknown Screen'))));
  }
}
```

<a><img src='images/navigator-2-easy.png' width=400></a>

### Ausführung

```dart
import 'package:flutter/material.dart';

class MyConfiguration {
  const MyConfiguration({this.isDetail = false, this.isUnknown = false});

  const MyConfiguration.details() : this(isDetail: true);

  const MyConfiguration.unknown() : this(isUnknown: true);

  const MyConfiguration.home() : this();

  final bool isDetail;
  final bool isUnknown;
}

class MyRouteParser extends RouteInformationParser<MyConfiguration> {
  const MyRouteParser() : super();

  @override
  Future<MyConfiguration> parseRouteInformation(
      RouteInformation routeInformation) async {
    final location = routeInformation.location!;
    final uri = Uri.parse(location);

    if (uri.pathSegments.isEmpty) {
      return const MyConfiguration.home();
    }

    if (uri.pathSegments.length == 1 && uri.pathSegments.first == 'details') {
      return const MyConfiguration.details();
    }

    return const MyConfiguration.unknown();
  }

  @override
  RouteInformation? restoreRouteInformation(MyConfiguration configuration) {
    if (configuration.isDetail) {
      return const RouteInformation(location: '/details');
    }
    if (configuration.isUnknown) {
      return const RouteInformation(location: '/404');
    }
    return const RouteInformation(location: '/');
  }
}

class MyRouterDelegate extends RouterDelegate<MyConfiguration>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin {
  @override
  MyConfiguration currentConfiguration = const MyConfiguration.unknown();

  @override
  final navigatorKey = GlobalKey<NavigatorState>();

  @override
  Future<void> setNewRoutePath(MyConfiguration configuration) async {
    currentConfiguration = configuration;
  }

  @override
  Widget build(BuildContext context) {
    final homePage = MaterialPage(
        key: const ValueKey('home'),
        child: Scaffold(
          appBar: AppBar(title: const Text('Home')),
          body: TextButton(
              onPressed: () {
                currentConfiguration = const MyConfiguration.details();
                notifyListeners();
              },
              child: const Text('Show Details')),
        ));

    final detailPage = MaterialPage(
        key: const ValueKey('details'),
        child: Scaffold(
          appBar: AppBar(title: const Text('Details')),
        ));

    final unknownPage = MaterialPage(
        key: const ValueKey('unknown'),
        child: Scaffold(
          appBar: AppBar(title: const Text('Unknown')),
        ));

    return Navigator(
      key: navigatorKey,
      pages: [
        homePage,
        if (currentConfiguration.isDetail)
          detailPage
        else if (currentConfiguration.isUnknown)
          unknownPage,
      ],
      onPopPage: (route, result) {
        if (!route.didPop(result)) {
          return false;
        }
        currentConfiguration = const MyConfiguration.home();
        notifyListeners();
        return true;
      },
    );
  }
}

void main() {
  runApp(MaterialApp.router(
      title: 'Navigator 2.0',
      routeInformationParser: const MyRouteParser(),
      routerDelegate: MyRouterDelegate()));
}
```


### Anmerkungen

* Ich erzeuge die `MaterialApp` mit dessen *named Constructor* `.route`: Ich übergebe ihm ein `RouteInformationParser` und ein `RouterDelegate`.

* Ich benötige außerdem einen frei definierbaren Datentyp für sogenannte *Configuration*-Objekte, um Informationen zwischen dem `RouterInformationParser` und dem `RouterDelegate` auszutauschen.

* `RouterInformationParser`:
  
  * `parseRouteInformation` liest die Adressleiste des Browsers aus und gibt dem System das entsprechende *Configuration*-Objekt zurück.

  * `restoreRouteInformation` erhält ein *Configuration*-Objekt und gibt dem Browser Informationen für dessen Adressleiste zurück.

* `RouterDelegate`:

  * `setNewRoutePath` erhält ein *Configuration*-Objekt und konfiguriert damit seine Variablen um damit die passende Seite aufzubauen.

  * `build` baut die Seite entsprechend seiner Variablen auf.

  * `currentConfiguration` gibt entsprechend seiner Variablen ein *Configuration*-Objekt zurück.

  * `navigatorKey` wird einmal zu Beginn erstellt und wird vom `Navigator`-Objekt der `build`-Funktion benötigt.

1. `notifyListeners` ist hier nicht nötig, denn nach `setNewRoutePath` ruft das System eigenständig `build` auf.

2. Hier scheint es zunächst so, als könne man auf `notifyListeners` verzichten: `onPopPage` wird aufgerufen, wenn ich die *Back*-Taste der *App-Bar* drücke und das darunter liegende `Page` erscheint wieder, ohne dass ein erneutes `build` notwendig ist. In der Zwischenzeit könnte sich aber das *Page*, das wieder erscheinen soll, verändert haben.