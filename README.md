# Dawa-Fast

An early-stage Flutter app skeleton built on GetX. It has a splash screen, an app shell, and the base classes that screens build on.

## Stack

- Flutter with GetX for state, routing and dependency injection
- Dio for the HTTP client (`lib/base/dio`)
- Firebase Cloud Messaging, local notifications and Remote Config
- English and Arabic strings (`lib/local`)

## Structure

- `lib/base`: base controller, repository, view and bindings classes
- `lib/fcm`: push notification and deep link handling
- `lib/local`: translations
- `lib/screens`: one folder per screen, each with its controller and bindings

## Run

```bash
flutter pub get
flutter run
```

Firebase needs your own `google-services.json` (Android) and `GoogleService-Info.plist` (iOS). The project targets Dart 2.19, so use a matching Flutter SDK.

## Security note

The app used to install an `HttpOverrides` class that accepted every TLS certificate. It was removed as a deliberate hardening change, so connections now use the platform's normal certificate validation. A backend with a self-signed certificate will be rejected; use a certificate from a trusted authority.
