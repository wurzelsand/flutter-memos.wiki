# Animations

## FadeIn und FadeOut mit Cubits

<a><img src="images/first-fade-animation.gif" width=300><a>

Ich baue das [Flutter-Tutorial](https://docs.flutter.dev/codelabs/implicit-animations) mit Cubits um: Das Bild einer Eule wird angezeigt, darunter ein Button. Nach einem Druck des Buttons tauchen langsam (Fade-In-Animation) unten Details zur Eule auf. Nach einem erneuten Druck des Buttons verschwinden die Details wieder langsam.

### Ausführung

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

enum Opacity {
  opaque(opacity: 1.0),
  transparent(opacity: 0.0);

  const Opacity({required this.opacity});

  final double opacity;
}

class FadeCubit extends Cubit<Opacity> {
  FadeCubit(Opacity opacity) : super(opacity);

  void fadeIn() => emit(Opacity.opaque);

  void fadeOut() => emit(Opacity.transparent);
}

const owlUrl =
    'https://raw.githubusercontent.com/flutter/website/master/src/images/owl.jpg';

class FadeInDemo extends StatelessWidget {
  const FadeInDemo({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return BlocBuilder<FadeCubit, Opacity>(
      builder: (context, state) {
        return Column(children: <Widget>[
          Image.network(owlUrl),
          if (state == Opacity.transparent)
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
            opacity: state.opacity,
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
      create: (_) => FadeCubit(Opacity.transparent),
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

## Transition

<a><img src="images/animation-size-opacity.gif" width = 300></a>

### Ausführung