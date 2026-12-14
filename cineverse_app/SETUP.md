# Quick Setup Guide

## API Key Configuration

You need your own TMDB API key. Get one at https://www.themoviedb.org/settings/api

### To Run Locally:

1. Open `lib/core/constants/api_config.dart`
2. Replace `YOUR_TMDB_API_KEY_HERE` with:
   ```dart
   static const String apiKey = 'your_tmdb_api_key';
   ```
3. Run: `flutter pub get && flutter run`

Do not commit your real key to the repository.

## Quick Commands

```bash
# Install dependencies
flutter pub get

# Run on device/emulator
flutter run

# Build release APK
flutter build apk --release
```

APK location: `build/app/outputs/flutter-apk/app-release.apk`
