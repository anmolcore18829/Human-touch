# Human Touch

A Flutter app for AI text detection and text humanization.

## What's included
- Full `lib/` source
- Modern Android v2 embedding scaffold
- Web folder
- Empty `assets/` folder so `pubspec.yaml` is valid
- Demo mode enabled by default if no backend is configured
- Responsive layout fixes for common overflow issues on small screens

## Run it
```bash
flutter pub get
flutter run
```

## If Android local.properties is missing
Create `android/local.properties` or run the project from a normal Flutter environment so Flutter can generate it automatically.
You can use `android/local.properties.example` as a reference.

## Real backend
Open `lib/services/ai_service.dart` and set your endpoint if you want real API-powered detection and humanization.
