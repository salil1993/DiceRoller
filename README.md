<h1 align="center">🎲 DiceRoller</h1>

<p align="center">
  A small Android app that rolls five dice and tells you what hand you rolled.
</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white">
  <img alt="Min SDK" src="https://img.shields.io/badge/min_SDK-16-blue">
</p>

> **Note:** This is a learning/demo project from my early Android days, kept here as a portfolio sample. It is not published on the Play Store.

## Features

- Tap the floating action button to roll five dice, shown as six-sided die drawables.
- The roll is evaluated and a headline is shown: five of a kind, four of a kind, full house, straight, three of a kind, two pairs, pair, or nothing special (logic in `DiceHelper.kt`).
- The current dice and headline survive screen rotation via `onSaveInstanceState`.
- A separate landscape layout (`layout-land/content_main.xml`).
- A lifecycle observer (`MyLifeCycleObserver`) logs lifecycle events to Logcat.

## Tech Stack

| Area | Choice |
| --- | --- |
| Language | Kotlin 1.3.72 (Kotlin Android Extensions for view access) |
| SDK | Min SDK 16, target/compile SDK 30 |
| Build | Android Gradle Plugin 4.1.2, Gradle 6.5 wrapper |
| Libraries | AndroidX AppCompat 1.0.2, Core KTX 1.0.1, ConstraintLayout 1.1.3, Material Components 1.0.0, Lifecycle Extensions 2.2.0 |
| Tests | Only the default Android Studio example unit/instrumented test stubs |

## Getting Started

1. Clone the repository: `git clone https://github.com/salil1993/DiceRoller.git`
2. Open the project folder in Android Studio (File > Open).
3. Let Gradle sync.
4. Pick an emulator or a connected device and press Run.

The project uses an older Android Gradle Plugin, so a recent Android Studio may ask you to upgrade the plugin or use a compatible JDK.

## Project Structure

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

## Known limitations

- `DiceViewModel` is an empty placeholder class.
- The project uses an older Android Gradle Plugin, so a recent Android Studio may ask you to upgrade the plugin or use a compatible JDK.

## Author

Built by **[Salil Samdarshy](https://github.com/salil1993)**
