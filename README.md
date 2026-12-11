# Flutter Dart starter: Bank Account Opening Liveness Check

Add passive liveness and face matching to a bank or fintech account-opening flow.

Use this template to explore bank account opening liveness check with the FaceOnLive SDK on Flutter (Dart).

## Files

```
bank-account-opening-sample-flutter/
├── README.md
├── .gitignore
├── lib/main.dart
├── lib/verification_service.dart
└── pubspec.yaml
```

## Prerequisites

- Flutter SDK
- An Android or iOS test device
- The FaceOnLive Flutter plugin from its repository

## Why this starter

- Digital account opening for banks and neobanks
- Passive liveness with no extra user actions
- Audit-friendly match scores for compliance review
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter), written in Dart
- Includes starter Dart source files for the app

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Flutter releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter).
4. Open the project in VS Code or Android Studio with the Flutter extension and run it on a test device.

Tip: Run `flutter doctor` before you start so missing toolchains show up early.

## Use case notes

Account opening rules differ by country and by institution. Keep the liveness decision on the server and store only the outcome your compliance team needs, not raw images.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Reference: [Face-Recognition-SDK-Flutter on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) for the engine, and the [FaceOnLive organization](https://github.com/FaceOnLive) for other SDKs.
