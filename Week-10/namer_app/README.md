# Namer App

My first Flutter app, built by following Google's codelab
[Your first Flutter app](https://codelabs.developers.google.com/codelabs/flutter-codelab-first).
It shows random English word pairs; you can like the ones you want and see them on a
favorites page.

## Codelab sections

Each section of the codelab is one commit on the `week-10-flutter` branch:

| Section | What it adds |
|---|---|
| 3. Get started | The project, the `english_words` and `provider` packages, and a page that shows a random word pair |
| 4. Add a button | A **Next** button; `MyAppState.getNext()` picks a new pair and calls `notifyListeners()` |
| 5. Make the app prettier | The `BigCard` widget: the pair in large text on a card in the theme's primary color, centered |
| 6. Add functionality | A favorites list in `MyAppState` and a **Like** button with a heart icon |
| 7. Add navigation rail | Two pages, Home and Favorites, chosen with a `NavigationRail` on the left |
| 8. Add a new page | The Favorites page: a `ListView` of the liked pairs |

## Extra: a Liquid Glass tab bar at the bottom

I did not like the navigation rail sitting on the left side, so I moved the navigation to the
bottom of the screen with Claude Code. It now uses iOS's own Liquid Glass tab bar through the
[`native_glass_navbar`](https://pub.dev/packages/native_glass_navbar) package (version 1.2.0),
which shows a native `UITabBar` inside the Flutter app. On Android, the web and older iOS
versions it falls back to Flutter's Material `NavigationBar`.

Version 1.2.0 is used because 2.x requires Flutter's standalone `material_ui` package, while the
codelab code uses `package:flutter/material.dart`.

## Run

Needs Flutter 3.50 or later; for an iPhone, Xcode 27 and a development team set in
`ios/Runner.xcworkspace` (Signing & Capabilities).

```bash
cd Week-10/namer_app
flutter pub get
flutter run            # pick the device: an iPhone, a simulator or Chrome
```
