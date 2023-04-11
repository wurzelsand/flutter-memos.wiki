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

* Build process failed:

  ```
  The macOS deployment target 'MACOSX_DEPLOYMENT_TARGET' is set to ... but the range of supported deployment target versions is ...
  ```

  Add the minimal deployment target to *Podfile*:

  ```ruby
  post_install do |installer|
    installer.pods_project.targets.each do |target|
      flutter_additional_macos_build_settings(target)
      # >>> insert
      target.build_configurations.each do |config|
        config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '10.14.6'
      end
      # <<<
    end
  end
  ```

## Keychain problems using Firebase on MacOS.

Open Xcode. Search for *Signing & Capablilities*.

<a><img src="images/keychain1.png" width=656></a>

<a><img src="images/keychain2.png" width=656></a>