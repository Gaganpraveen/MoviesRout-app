# Quick Setup Guide

## API Key Configuration

**Your TMDB API Key:** `your_tmdb_api_key`

### To Run Locally:

1. Open `lib/core/constants/api_config.dart`
2. Replace `YOUR_TMDB_API_KEY_HERE` with:
   ```dart
   static const String apiKey = 'your_tmdb_api_key';
   ```
3. Run: `flutter pub get && flutter run`

### For GitHub (API Key Masked):
The project is already set up with a placeholder. Push as-is.
Anyone cloning needs their own TMDB API key.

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
