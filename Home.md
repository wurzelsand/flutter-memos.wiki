Just for me

Offline Flutter Documentation (600 MB; entpackt > 8 GB):

```
wget https://api.flutter.dev/offline/flutter.docset.tar.gz
```

[Online Flutter Documentation](https://api.flutter.dev/index.html)

## MacOS app cannot load assets from internet?
entitlements: [Animations](Animations)

## Desktop app window title, window size?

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

## Build process failed

```
The macOS deployment target 'MACOSX_DEPLOYMENT_TARGET' is set to ... but the range of supported deployment target versions is ...
```

Add the minimal deployment target to *Podfile*:

```ruby
platform :osx, '10.14'
inhibit_all_warnings! # optional
...
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_macos_build_settings(target)
    # >>>
    target.build_configurations.each do |config|
      config.build_settings.delete 'MACOSX_DEPLOYMENT_TARGET'
      # config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '10.14'
    end
    # <<<
  end
end
```

* There are `Pods` which could actually be deployed on older MacOS versions, e.g. MacOS 10.9. However, newer Xcode versions cannot compile for older MacOS, e.g. not for MacOS 10.9 but only for MacOS 10.13 and above. So the minimum deployment target must be raised, e.g. from MacOS 10.9 to 10.14. However, the minimum deployment target must not exceed that of `Runner`. For example, if `Runner` requires at least MacOS 10.14, the `Pods` must also not require a higher version.

## Keychain problems using Firebase on MacOS.

Open Xcode. Search for *Signing & Capablilities*.

<a><img src="images/keychain1.png" width=656></a>

<a><img src="images/keychain2.png" width=656></a>

## Empty Flutter project with Dart only repository

```
flutter create --empty flutter_with_repository
cd flutter_with_repository
mkdir packages
cd packages
dart create --template=package my_repository
```

Excerpt:

```
├── pubspec.yaml
├── lib
│   └── main.dart
└── packages
    └── my_repository
        ├── lib
        │   ├── my_repository.dart
        │   └── src
        │       └── my_repository_base.dart
        └── pubspec.yaml
```

**pubspec.yaml** at top file level:

```yaml
name: flutter_with_repository
description: A new Flutter project.
publish_to: 'none'
version: 0.1.0

environment:
  sdk: '>=3.0.5 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  my_repository:
    path: packages/my_repository

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^2.0.0

flutter:
  uses-material-design: true
```

**main.dart**:

```dart
import 'package:flutter/material.dart';
import 'package:my_repository/my_repository.dart';

void main() {
  runApp(const MainApp());
}

...
```

## Open Zip-File in web and save extracted file in memory

```dart
import 'dart:typed_data';

import 'package:archive/archive.dart';
import 'package:file/file.dart';
import 'package:file/memory.dart';
import 'package:file_selector/file_selector.dart';

XTypeGroup typeGroup = XTypeGroup(label: 'Zip', extensions: ['zip']);
// open native dialog:
XFile? xFile = await openFile(acceptedTypeGroups: [typeGroup]);
Uint8List bytes = await xFile!.readAsBytes();
Archive archive = ZipDecoder().decodeBytes(bytes);
Uint8List? content = archive.files[0].rawContent?.toUint8List();
MemoryFileSystem fileSystem = MemoryFileSystem();
// no dart:io, therefore can be used in web applications:
File memoryFile = fileSystem.file('xyz.m4a');
await memoryFile.writeAsBytes(content!);
```