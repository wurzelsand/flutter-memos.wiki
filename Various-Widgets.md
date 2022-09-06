# Various Widgets

## LayoutBuilder

If a widget wants to be built differently, depending on the space available to it, a `LayoutBuilder` could be used. For example, a widget wants to display image and text if there is enough space. And if the space is not enough, it wants to display only the image instead.

Here I'm using a `LayoutBuilder` that shows the maximum space available to it as a red rectangle. A green rectangle above it represents how big it should be at least.

<a><img src="images/layout-builder-red-green.png" width=300></a>

The red rectangle is 300x400, the green one 100x200.

### Implementation

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const TestApp());
}

class TestApp extends StatelessWidget {
  const TestApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Center(
        child: Container(
          constraints: const BoxConstraints(
              minWidth: 100, minHeight: 200, maxWidth: 300, maxHeight: 400),
          child: LayoutBuilder(builder: (context, constraints) {
            return Stack(
              children: [
                Container(
                    color: Colors.red,
                    width: constraints.maxWidth,
                    height: constraints.maxHeight),
                Container(
                    color: Colors.green,
                    width: constraints.minWidth,
                    height: constraints.minHeight),
              ],
            );
          }),
        ),
      ),
    );
  }
}
```

## SlideTransition

<a><img src="images/slide-transition.gif" width=400></a>

### Implementation

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'untitled',
      home: MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller =
      AnimationController(duration: const Duration(seconds: 2), vsync: this);

  late final Animation<Offset> _animation =
      Tween<Offset>(begin: Offset.zero, end: const Offset(1, 0)).animate( // #1
          CurvedAnimation(parent: _controller, curve: Curves.easeOutQuint));

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SlideTransition(
        position: _animation,
        child: InkWell(
          onTap: () async {
            try {
              await _controller.forward().orCancel;
            } on TickerCanceled {
              // the animation got canceled, probably because it was disposed of
            }
            _controller.reset();
          },
          child: Container(
            width: 100,
            height: 100,
            margin: const EdgeInsets.all(50),
            color: Colors.red,
          ),
        ),
      ),
    );
  }
}
```

### Notes

1. `Offset(1, 0)` means: 1 unit to the right, where the size of a unit depends on the size of `SlideTransitions` child: In this case 200 pixels (`Containers` width + 2 * `margin`).

## `CustomPaint`

<a><img src="images/custom-paint-green-circle.png" width=300></a>

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: MyHomePage(),
    );
  }
}

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return CustomPaint(
      painter: MyCustomPainter(),
      child: ConstrainedBox(constraints: const BoxConstraints.expand()),
    );
  }
}

class MyCustomPainter extends CustomPainter {
  double _radius = 0;

  @override
  void paint(Canvas canvas, Size size) {
    _radius = size.shortestSide / 2;
    canvas.drawCircle(Offset(size.width / 2, size.height / 2), _radius,
        Paint()..color = Colors.green);
  }

  @override
  bool shouldRepaint(covariant MyCustomPainter oldDelegate) {
    return false; // #1
  }
}
```

### Notes

1. Usually we should compare `this` with `oldDelegate`. But in this case, it does not seem necessary: `paint` is always called anyway when the window size changes, without `shouldRepaint` being called at all.

## `FutureBuilder`

<a><img src="images/future-builder-hello.gif" width=300></a>

### Implementation

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: MyWidget(),
      ),
    );
  }
}

class MyWidget extends StatelessWidget {
  MyWidget({super.key});

  final Future<String> hello =
      Future.delayed(const Duration(seconds: 4), () => 'Hello');

  @override
  Widget build(BuildContext context) {
    return FutureBuilder(
      future: hello,
      builder: ((context, snapshot) {
        final text = snapshot.connectionState == ConnectionState.done
            ? snapshot.data ?? ''
            : 'waiting';
        return Text(text, style: const TextStyle(fontSize: 64));
      }),
    );
  }
}
```