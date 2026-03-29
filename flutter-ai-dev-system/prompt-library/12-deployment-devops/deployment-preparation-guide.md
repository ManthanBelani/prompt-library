# Deployment Preparation Guide

## Purpose

Use this prompt to prepare a Flutter application for production deployment to App Store and Play Store.

## Instructions for AI

1. Verify Flutter/Dart SDK versions
2. Check pubspec.yaml for dependency versions
3. Review build configuration files
4. Verify iOS configuration (Podfile, Info.plist)
5. Verify Android configuration (build.gradle, AndroidManifest)
6. Check signing configurations
7. Review environment variables
8. Verify analytics/crash reporting setup
9. Check ProGuard/R8 obfuscation settings
10. Review performance monitoring
11. Verify testing completion
12. Check build variants (debug, release)

## User Input Format

- Target platforms (iOS/Android):
- Deployment targets:
- Current Flutter version:
- Any build issues encountered:

## Example Usage

**Developer Request:**
"I need to deploy my Flutter app to both App Store and Play Store. What should I check before deploying?"

**AI Response:**

### Pre-Deployment Checklist

#### 1. Dependencies
```bash
# Update all dependencies
flutter pub upgrade

# Check for outdated
flutter pub outdated

# Get latest versions
flutter pub upgrade --major-versions
```

#### 2. Build Verification
```bash
# Test iOS release build
flutter build ios --release --no-codesign

# Test Android release build
flutter build apk --release

# Verify APK location
ls build/app/outputs/flutter-apk/
```

#### 3. iOS Configuration
- [ ] Update iOS minimum deployment target (iOS 12+)
- [ ] Configure App Icons
- [ ] Update Info.plist with required permissions
- [ ] Set up push notifications certificates
- [ ] Configure App Store listing assets

#### 4. Android Configuration
- [ ] Update minSdkVersion (21+)
- [ ] Configure signing (keystore)
- [ ] Update versionCode and versionName
- [ ] Enable ProGuard for release
- [ ] Configure Google Play App Signing

#### 5. Critical Settings
- [ ] Enable HTTPS everywhere
- [ ] Disable debug flags in release
- [ ] Configure crash reporting (Firebase Crashlytics)
- [ ] Set up analytics
- [ ] Configure error monitoring (Sentry)

### Build Commands

**iOS:**
```bash
flutter build ios --release
```

**Android:**
```bash
flutter build apk --release
# or
flutter build appbundle --release
```
