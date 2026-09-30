# Signals

## Einfacher Counter mit globalem Signal

```dart
import 'package:flutter/material.dart';
import 'package:signals_flutter/signals_flutter.dart';

final counter = signal(0);

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text('Signals with Global Signal')),
        body: Center(
          child: SignalBuilder(builder: (context) => Text('Value: $counter')),
        ),
        floatingActionButton: FloatingActionButton(
          onPressed: () => counter.value++,
          child: Icon(Icons.add),
        ),
      ),
    );
  }
}
```

## Signals mit Service Locator GetIt

```dart
import 'package:flutter/material.dart';
import 'package:get_it/get_it.dart';
import 'package:signals_flutter/signals_flutter.dart';

// --- DATA LAYER ---
class WeatherRepository {
  Future<String> fetchWeatherFromServer(String city) async {
    await Future.delayed(const Duration(seconds: 1));
    return '21°C, leicht bewölkt in $city';
  }
}

// --- LOGIC LAYER ---
class WeatherController {
  final WeatherRepository _repository;
  WeatherController(this._repository);

  final weatherData = signal<String?>(null);
  final isLoading = signal<bool>(false);

  Future<void> loadWeather(String city) async {
    isLoading.value = true;
    try {
      final result = await _repository.fetchWeatherFromServer(city);
      weatherData.value = result;
    } catch (e) {
      weatherData.value = 'Fehler beim Laden';
    } finally {
      isLoading.value = false;
    }
  }
}

// --- DEPENDENCY INJECTION ---
final di = GetIt.instance;

void setupArchitecture() {
  di.registerLazySingleton(() => WeatherRepository());
  di.registerLazySingleton(() => WeatherController(di<WeatherRepository>()));
}

// --- MAIN START ---
void main() {
  // Zwingt die Flutter-Engine zur korrekten Initialisierung vor dem Isolat-Start
  WidgetsFlutterBinding.ensureInitialized();

  // 1. Diese Zeile schaltet die automatischen Konsolen-Logs von Signals ab:
  // SignalsObserver.instance = null;

  // 2. (Optional) Wenn du auch das Tracking für die Flutter DevTools deaktivieren willst:
  // signalsDevToolsEnabled = false;

  setupArchitecture();
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: WeatherScreen());
  }
}

// --- PRESENTATION LAYER (UI) ---
class WeatherScreen extends StatelessWidget {
  const WeatherScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = di<WeatherController>();

    return Scaffold(
      appBar: AppBar(title: const Text('Wetter App (Signals & GetIt)')),
      body: Center(
        // Hier ist der korrekte SignalBuilder
        child: SignalBuilder(
          builder: (context) {
            if (controller.isLoading.value) {
              return const CircularProgressIndicator();
            }

            return Text(
              controller.weatherData.value ?? 'Noch keine Daten geladen.',
              style: const TextStyle(fontSize: 20),
            );
          },
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => controller.loadWeather('Dresden'),
        child: const Icon(Icons.refresh),
      ),
    );
  }
}
```

## Riverpod Beispiel mit Signals umgesetzt

[signals_instead_riverpod_providers.dart](https://github.com/wurzelsand/flutter-memos/blob/main/signals_instead_riverpod_providers.dart)

## Regeln für das State-Management mit GetIt + Signals

Beim Einsatz von **GetIt** (als Service-Locator) in Kombination mit **Signals** (für reaktive Zustände) kann die Architektur einer App bei unbedachtem Vorgehen schnell unübersichtlich werden. Die folgenden Regeln dienen als Leitplanken, um deinen Code sauber, performant und frei von Memory Leaks zu halten.

1. **Nutze `.readonly()` für den Export**<br>
Mach alle Signals in deinen GetIt-Services `private` und biete der UI nur ein `ReadonlySignal` an. Das zwingt dich und dein Team dazu, die verändernde Logik direkt im Service zu kapseln, anstatt sie über die gesamte App zu verstreuen.

2. **Widgets lösen nur Aktionen aus**<br>
Ein Widget sollte niemals Business-Logik berechnen oder Werte direkt in GetIt-Instanzen überschreiben. Das Widget agiert rein als Konsument und Signalgeber; es sagt dem Service lediglich über explizite Methoden, was zu tun ist (z. B. `userService.login(...)` oder `cartService.addItem(...)`).

3. **Vermeide, dass Signals andere Signals außerhalb ihres Bereichs mutieren**<br>
Ein `effect` in Service A sollte nicht das Signal in Service B direkt verändern. Wenn Service B von den Daten aus Service A abhängt, nutze dafür lieber ein `computed` Signal, welches die Abhängigkeit deklarativ und automatisch auflöst.

4. **Achte auf den Lifecycle bei kurzlebigen Instanzen**<br>
Wenn du aktive Beobachter wie `effect` in temporären Factory- oder Scoped-Instanzen (oder direkt in Widgets) erstellst, die von globalen GetIt-Singletons abhängen, baut sich eine permanente Listener-Verbindung auf. Das Singleton hält dadurch eine Referenz auf diese Instanz. Du musst diese aktiven Abonnements beim Schließen zwingend über den Aufruf der zurückgegebenen Funktion (`disposeFunction = effect((){}) ... disposeFunction()`) aufräumen, um Memory Leaks zu verhindern.

    Passive Datenstrukturen wie `signal` oder `computed` benötigen dieses manuelle Aufräumen hingegen nicht. Da sie als reine Datencontainer fungieren oder Werte nur verzögert (lazy) auswerten, gehen sie automatisch in einen isolierten Zustand über, sobald keine aktiven UI-Listener mehr auf sie zugreifen. Sie erzeugen von sich aus keine Memory Leaks und werden vom Dart Garbage Collector zuverlässig abgeräumt.

5. **Bündele zusammenhängende Updates mit `batch()`**<br>
Wenn eine einzige Benutzeraktion mehrere Signals gleichzeitig verändert – selbst wenn diese über verschiedene GetIt-Services verteilt sind –, wickle die Aufrufe in ein `batch()` ein. Das verhindert unruhige Zwischenzustände (Glitches) sowie doppelte, ressourcenfressende Berechnungen in nachgelagerten Elementen und deiner UI.

7. **GetIt-Auflösung nach Widget-Typ trennen**<br>
In einem StatefulWidget sollten über GetIt aufgelöste Services immer als Instanzvariablen (Felder des State-Objekts) deklariert werden, um wiederholte Lookups bei jedem Rebuild zu vermeiden. In einem StatelessWidget hingegen löst du die Instanz direkt innerhalb der build(context)-Methode auf. Nur so bleibt der const-Konstruktor des Widgets erhalten, was für Flutters Rendering-Performance und das effiziente Überspringen unveränderter Widget-Bäume essenziell ist.

7. **Keine Schreibzugriffe innerhalb von `build(context)`**<br>
Verändere niemals den Wert eines Signals direkt innerhalb der `build`-Methode (z. B. `mySignal.value = 4711`). Die `build`-Methode dient rein der deklarativen UI-Erstellung und muss zwingend frei von Seiteneffekten sein. Zustandsänderungen während des Rendering-Vorgangs verstoßen gegen Flutters Lebenszyklus und provozieren Endlosschleifen sowie Darstellungsfehler. Führe Mutationen ausschließlich in expliziten Event-Callbacks aus (z. B. `onPressed`) oder nutze `SignalEffect` für asynchrone Seiteneffekte innerhalb des Widget-Baums.

    ```dart
    class AutoIncrementWidget extends StatelessWidget {
      const AutoIncrementWidget({
        super.key,
        required this.counter,
        required this.child,
      });

      final Signal<int> counter;
      final Widget child;

      @override
      Widget build(BuildContext context) {
        return SignalEffect(
          callback: (context) {
            // Read using peek to avoid subscribing/triggering loop
            final currentVal = counter.peek();
            
            if (currentVal < 5) {
              // Mutate the signal safely
              counter.value = currentVal + 1;
            }
          },
          child: child,
        );
      }
    }
    ```
    
    Nur in reaktiven Kontexts kann `.value` ein Signal abonnieren:

    * `effect`
    * `computed`
    * `SignalBuilder`
    * `SignalWidget` / `SignalStatefulWidget`
    * `SignalEffect` / `SignalListener`
    * `SignalCustomPaint` / `SignalPainterWidget`

    Außerhalb dieser reaktiven Kontexts ist daher `.peek()` nicht zwingend erforderlich
