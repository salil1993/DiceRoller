# DiceRoller

A small Android app that rolls five dice and tells you what hand you rolled.

> **Note:** This is a learning/demo project from my early Android days, kept here as a portfolio sample. It is not published on the Play Store.

## Features

- Tap the floating action button to roll five dice, shown as six-sided die drawables.
- The roll is evaluated and a headline is shown: five of a kind, four of a kind, full house, straight, three of a kind, two pairs, pair, or nothing special (logic in `DiceHelper.kt`).
- The current dice and headline survive screen rotation via `onSaveInstanceState`.
- A separate landscape layout (`layout-land/content_main.xml`).
- A lifecycle observer (`MyLifeCycleObserver`) logs lifecycle events to Logcat.

## Tech stack

- Language: Kotlin 1.3.72 (Kotlin Android Extensions for view access)
- Min SDK 16, target/compile SDK 30
- Android Gradle Plugin 4.1.2, Gradle 6.5 wrapper
- Libraries: AndroidX AppCompat 1.0.2, Core KTX 1.0.1, ConstraintLayout 1.1.3, Material Components 1.0.0, Lifecycle Extensions 2.2.0
- Tests: only the default Android Studio example unit/instrumented test stubs

## Build and run

1. Clone the repository: `git clone https://github.com/salil1993/DiceRoller.git`
2. Open the project folder in Android Studio (File > Open).
3. Let Gradle sync, then pick an emulator or a connected device and press Run.

The project uses an older Android Gradle Plugin, so a recent Android Studio may ask you to upgrade the plugin or use a compatible JDK.

## Project structure

```
app/src/main/
  java/com/example/diceroller/
    MainActivity.kt          UI, rolling and state saving
    util/DiceHelper.kt       dice rolling and hand evaluation
    MyLifeCycleObserver.kt   lifecycle logging
    Constants.kt             log tag and saved-state keys
    viewModel/DiceViewModel.kt   empty placeholder class
  res/                       layouts (portrait and landscape), die drawables, strings
```

## Author

Salil Samdarshy - https://github.com/salil1993
