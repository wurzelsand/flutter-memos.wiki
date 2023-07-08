# Firebase
[flutter.dev/codelabs](https://docs.flutter.dev/codelabs)

[Codelab: Set up firebase authentication](https://firebase.google.com/codelabs/firebase-auth-in-flutter-apps#1)

[Codelab: App with authentication and firestore database](https://firebase.google.com/codelabs/firebase-get-to-know-flutter#0)

[Host your app](https://levelup.gitconnected.com/how-to-host-your-flutter-web-app-with-firebase-hosting-67d3e4657002)

# Firebase and hosting

Starting from the first Firebase codelab from Google, we create a program that runs on iOS, Android, macOS and web. We also host it on Firebase.

1. [Open Firebase Console.](https://console.firebase.google.com)
2. Add a project with an arbitrary name, here: "Attentive Bloom"
   * Project name: "Attentive Bloom"
   * Disable Google Analytics
3. Click "Authentication" image button.
   * Sign-in method
   * Enable Email/Password
4. Open your editor, e.g. Visusal Code.
5. Choose "Flutter: New Project"
   * Name: "attentive_bloom"
6. Open terminal. Choose applications root directory.
   * `firebase login`
   * `firebase projects:list` (to see *attentivebloom*)
   * `flutterfire configure`
     * Select *attentivebloom*. File *firebase_options.dart* is generated.
   * `flutter pub add firebase_core`
   * `flutter pub add firebase_auth`
   * `flutter pub add flutterfire_ui`
7. Write your app. Code: see below.
8. Running on MacOS will fail:
   * To *macos/Podfile* add:
      ```pod
      target.build_configurations.each do |config|
        config.build_settings.delete 'MACOSX_DEPLOYMENT_TARGET'
      end
      ```
      after line:
      ```pod
      flutter_additional_macos_build_settings(target)
      ```
    * To *Runner/DebugProfile.entitlements* and *Runner/Release.entitlements* add
      ```entitlements
      <key>com.apple.security.network.client</key>
	  <true/>
      ```
    * Maybe [keychain problems.](https://github.com/wurzelsand/flutter-memos/wiki#keychain-problems-using-firebase-on-macos)
9. [Open Firebase Console](https://console.firebase.google.com) and choose *Project Overview*.
10. To *add an app to get started* click web-icon.
    * Register app: "Attentive Bloom".
    * Enable *Also set up Firebase Hosting*.
    * *next* => *next* => Deploy to Firebase Hosting
11. Change to terminal:
    * `firebase login`
    * `firebase init`
      * Choose *Hosting: Configure files*.
      * public directory: "build/web"
      * single page app: "yes"
      * Github: "no"
    * `flutter build web`
    * `firebase deploy`

**main.dart:**

```dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/material.dart';
import 'package:flutterfire_ui/auth.dart';

import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: AuthGate(),
    );
  }
}

class AuthGate extends StatelessWidget {
  const AuthGate({super.key});

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<User?>(
      stream: FirebaseAuth.instance.authStateChanges(),
      builder: (context, snapshot) {
        if (!snapshot.hasData) {
          return const SignInScreen(
            providerConfigs: [
              EmailProviderConfiguration(),
            ],
          );
        }
        return const HomeScreen();
      },
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        actions: [
          IconButton(
            icon: const Icon(Icons.person),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute<ProfileScreen>(
                  builder: (context) => ProfileScreen(
                    appBar: AppBar(
                      title: const Text('User Profile'),
                    ),
                    actions: [
                      SignedOutAction((context) {
                        Navigator.of(context).pop();
                      })
                    ],
                    children: const [
                      Text('You can customize the profile screen here'),
                    ],
                  ),
                ),
              );
            },
          )
        ],
        automaticallyImplyLeading: false,
      ),
      body: Center(
        child: Column(
          children: [
            const Icon(Icons.celebration),
            Text(
              'Welcome!',
              style: Theme.of(context).textTheme.displaySmall,
            ),
            const SignOutButton(),
          ],
        ),
      ),
    );
  }
}
```

## Waiting for email verification

1. Add `async`:

    ```dart
    import 'dart:async';
    ```

2. Add `actions`-parameter to `SignInScreen`:

    ```dart
    actions: [
      AuthStateChangeAction((context, state) {
        if (state is UserCreated) {
          state.credential.user?.sendEmailVerification();
        }
      }),
    ],
    ```
3. Create stream:

    ```dart
    Stream<User?> getEmailVerifiedUser() async* {
      bool finished = false;
      while (!finished) {
        final user = FirebaseAuth.instance.currentUser;
        await user?.reload();
        if (user == null) {
          finished = true;
          yield null;
        } else if (user.emailVerified) {
          finished = true;
          yield user;
        } else {
          await Future.delayed(const Duration(seconds: 5));
        }
      }
    }
    ```

4. Use Stream to decide wether to return `HomeScreen` or `WaitingForEmailVerificationScreen`:

    ```dart
    return StreamBuilder<User?>(
      stream: getEmailVerifiedUser(),
      builder: (context, snapshot) {
        if (snapshot.hasData) {
          return const HomeScreen();
        }
        return const WaitingForEmailVerificationScreen();
      },
    );
    ```

    ```dart
    class WaitingForEmailVerificationScreen extends StatelessWidget {
      const WaitingForEmailVerificationScreen({super.key});

      @override
      Widget build(BuildContext context) {
        return const Column(
          children: [
            Text('Waiting for email verification'),
            SignOutButton(),
          ],
        );
      }
    }
    ```

## Use Firestore to grant access only to selected users

1. [Open Firebase Console.](https://console.firebase.google.com)
2. *Build/Firestore Database*: Click "Create database" image button.
   1. Start in **test mode**.
   2. Choose cloud location.
3. Terminal: `flutter pub add cloud_firestore`

4. Add `cloud_firestore.dart`:
    ```dart
    import 'package:cloud_firestore/cloud_firestore.dart';
    ```
5. Change `actions` for `SignInScreen` by creating a Firestore collection `profile` and adding documents with fields `email`, `uid` and `permission`:
    ```dart
    actions: [
      AuthStateChangeAction((context, state) {
        if (state is UserCreated) {
          final user = state.credential.user;
          if (user == null) return;
          FirebaseFirestore.instance.collection('profile').add({
            'uid': user.uid,
            'email': user.email,
            'permission': false,
          });
          user.sendEmailVerification();
        }
      }),
    ],
    ```
6. Instead of returning `HomeScreen` after email verification, listen to `profile` collection:
    ```dart
    final user = snapshot.data!;
    return StreamBuilder(
      stream: FirebaseFirestore.instance
          .collection('profile')
          .snapshots(),
      builder: (context, snapshot) {
        if (snapshot.hasData) {
          final allProfiles = snapshot.data!.docs;
          final profileOfCurrentUser = allProfiles.firstWhere(
              (profile) => profile.data()['uid'] == user.uid);
          if (profileOfCurrentUser.data()['permission'] == true) {
            return const HomeScreen();
          }
        }
        return const WaitingForPermissionScreen();
      },
    );
    ```
    ```dart
    class WaitingForPermissionScreen extends StatelessWidget {
      const WaitingForPermissionScreen({super.key});

      @override
      Widget build(BuildContext context) {
        return const Column(
          children: [
            Text('Waiting for permission'),
            SignOutButton(),
          ],
        );
      }
    }
    ```
7. Go to *Rules* tab of *Cloud Firestore* where you find something like this:
    ```
    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /{document=**} {
          allow read, write: if
              request.time < timestamp.date(2023, 6, 23);
        }
      }
    }
    ```
    Change it to:
    ```
    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /profile/{entry} {
          allow read: if request.auth.uid != null;
          allow write: if request.auth.uid != null
              && request.resource.data.uid == request.auth.uid
              && request.resource.data.permission == false
        }
      }
    }
    ```

    [Security Rules](https://firebase.google.com/docs/rules/basics)

    If you want to see all users email verification status:

    ```
    firebase auth:export /dev/stdout --format json | grep "email"
    ```
