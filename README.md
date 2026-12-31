# Calculator

A Flutter calculator with two themes. The light and the dark calculator share the same logic and differ in layout and colour.

![Calculator, light and dark](mm1.jpg)

## Features

- The four operations, percent, decimal and double zero, with AC and equals
- A light and a dark calculator screen, switched with a toggle at the top of the screen
- The expression shows above the result as you type
- Sized with `flutter_screenutil` so the keypad holds its shape on different screens

## How it is built

    lib/
    ├── main.dart
    ├── screens/calculation.dart   # the calculation logic shared by both themes
    └── screens/darkcal.dart       # the calculator screen and keypad

## Stack

Flutter, Dart, `flutter_screenutil`, `smooth_gradient`, `animated_toggle_switch`.

## Running it

    git clone https://github.com/alaazoom/calculator.git
    cd calculator
    flutter pub get
    flutter run
