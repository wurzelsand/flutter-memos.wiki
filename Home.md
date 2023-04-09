Just for me

Offline Flutter Documentation (600 MB; entpackt > 8 GB):

```
wget https://api.flutter.dev/offline/flutter.docset.tar.gz
```

[Online Flutter Documentation](https://api.flutter.dev/index.html)

* Desktop app cannot load assets from internet? [Animations](Animations)

* Desktop app window title, window size?

  before `runApp`:

  ```dart
  import 'package:window_size/window_size.dart';
  ...
  
  if (!kIsWeb && (Platform.isWindows || Platform.isLinux || Platform.isMacOS)) {
    WidgetsFlutterBinding.ensureInitialized();
    setWindowTitle('Provider Counter');
    setWindowMinSize(const Size(windowWidth, windowHeight));
    setWindowMaxSize(const Size(windowWidth, windowHeight));
    getCurrentScreen().then((screen) {
      setWindowFrame(Rect.fromCenter(
        center: screen!.frame.center,
        width: windowWidth,
        height: windowHeight,
      ));
    });
  }
  ```

  *pubspec.yaml* under dependencies:

  ```yaml
  window_size:
  git:
      url: https://github.com/google/flutter-desktop-embedding.git
      path: plugins/window_size
  ``` 