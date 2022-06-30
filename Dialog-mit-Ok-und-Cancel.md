# Dialog mit Ok und Cancel

Dialog Windows-Desktop:

<a><img src="images/dialog-windows.png" width=400></a>

Dialog Linux-Desktop, MacOS etc.:

<a><img src="images/dialog-linux.png" width=400></a>

### Ausführung

```dart
import 'package:flutter/material.dart';
import 'dart:io' show Platform;

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: ExampleWidget(),
      ),
    );
  }
}

class ExampleWidget extends StatelessWidget {
  ExampleWidget({super.key});
  final buttonDirection =
      Platform.isWindows ? TextDirection.rtl : TextDirection.ltr;

  @override
  Widget build(BuildContext context) {
    return Center(
        child: ElevatedButton(
            onPressed: () {
              showDialog(
                context: context,
                builder: (ctx) => SimpleDialog(
                  contentPadding: const EdgeInsets.all(12),
                  children: [
                    const Text('Do you really want to exit?'),
                    const SizedBox(height: 24),
                    Row(
                      children: [
                        const Spacer(),
                        Row(
                          textDirection: buttonDirection,
                          children: [
                            TextButton(
                                onPressed: () => {Navigator.pop(ctx, false)},
                                child: const Text('Cancel')),
                            TextButton(
                                onPressed: () => {Navigator.pop(ctx, true)},
                                child: const Text('Ok'))
                          ],
                        ),
                      ],
                    ),
                  ],
                ),
              );
            },
            child: const Text('Open')));
  }
}
```