# Changelog

## 2.1.0
* Flutter 3.50: the library imports `package:flutter/widgets.dart` instead of the deprecated `package:flutter/material.dart`; it no longer depends on Material.
* Requires Dart `^3.14.0` and Flutter `>=3.50.0`. Older toolchains keep resolving 2.0.2.
* `flutter_lints ^6.0.0`; `material_ui` only for the example. Applied `dart fix` and the current `dart format` style.

## 2.0.2
* Clean libs.
* Format

## 2.0.1
* Update `intl` to latest version.

## 2.0.0
* Breaking changes:
  * Change name of class for `WidgetSnapshot`.
  * Now just need use one function for widget capture `capture`.
  * Now the capture is done through a `GlobalKey`.
  * The `capture` function returns a `SnapshotResult` object, which contains the image properties such as: `byteData`, `uint8list`, `imageFromMemory` and `bytesImage`.

## 1.0.6
## 1.0.5
* Upgrade SDK.

## 1.0.4
* Dart format.

## 1.0.3
* Now you can add custom TextDirection and custom GlobalKey.
* Minor changes for dart convention.

## 1.0.2
* Now you can adjust the fit of your images.
* The quality of the generated image is superior.
* Use of context to capture image.

## 1.0.1

* Complete Readme.
* Update Example to flutter 3.10.
* Add photos.

## 1.0.0

* Version stable.