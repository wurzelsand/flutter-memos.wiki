# Animations

## FadeIn und FadeOut mit Cubits

<a><img src="images/first-fade-animation.gif" width=300><a>

Ich baue das [Flutter-Tutorial](https://docs.flutter.dev/codelabs/implicit-animations) mit Cubits um: Das Bild einer Eule wird angezeigt, darunter ein Button. Nach einem Druck des Buttons tauchen langsam (Fade-In-Animation) unten Details zur Eule auf. Nach einem erneuten Druck des Buttons verschwinden die Details wieder langsam.

### Ausführung

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

class FadeCubit extends Cubit<double> {
  FadeCubit() : super(0);

  void fadeIn() => emit(1);

  void fadeOut() => emit(0);
}

const owlUrl =
    'https://raw.githubusercontent.com/flutter/website/master/src/images/owl.jpg';

class FadeInDemo extends StatelessWidget {
  const FadeInDemo({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return BlocBuilder<FadeCubit, double>(
      builder: (context, state) {
        return Column(children: <Widget>[
          Image.network(owlUrl),
          if (state < 0.5)
            TextButton(
              child: const Text(
                'Show Details',
                style: TextStyle(color: Colors.blueAccent),
              ),
              onPressed: () => context.read<FadeCubit>().fadeIn(),
            )
          else
            TextButton(
              child: const Text(
                'Hide Details',
                style: TextStyle(color: Colors.blueAccent),
              ),
              onPressed: () => context.read<FadeCubit>().fadeOut(),
            ),
          AnimatedOpacity(
            duration: const Duration(seconds: 2),
            opacity: state,
            child: Column(
              children: const [
                Text('Type: Owl'),
                Text('Age: 39'),
                Text('Employment: None'),
              ],
            ),
          )
        ]);
      },
    );
  }
}

class MyPage extends StatelessWidget {
  const MyPage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => FadeCubit(),
      child: const FadeInDemo(),
    );
  }
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: MyPage(),
        ),
      ),
    );
  }
}

void main() {
  runApp(
    const MyApp(),
  );
}
```