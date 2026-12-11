# Exam identity check in Flutter

Verifies the test taker when the exam starts. I put this together in Dart for Flutter.

Single capture at login, with a second check if the proctor flags the session.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Not production code. Review the thresholds before you ship anything.
