# FFmpegKit Migration Guide 2025 (Flutter)

## Current Configuration
- FFmpegKit Version: 6.0
- Flutter Plugin Implementation
- Android Configuration:
  - Minimum SDK: 24
  - Target SDK: 33
  - NDK Version: 22.1.7171670

## Background
As of April 1st, 2025, FFmpegKit has been officially retired and all binaries have been removed. This document outlines the steps to migrate to a community-maintained fork.

## Flutter-Specific Migration Steps

1. **Backup Your Project**
   ```bash
   git checkout -b ffmpeg-migration-2025
   ```

2. **Update Flutter Dependencies**
   In your `pubspec.yaml`, replace the FFmpegKit dependency:

   Old dependency (remove):
   ```yaml
   dependencies:
     ffmpeg_kit_flutter: ^6.0.0
   ```

   New dependency (add):
   ```yaml
   dependencies:
     ffmpeg_kit_flutter_community: ^7.0.0  # Use community-maintained fork
   ```

3. **Update Import Statements**
   Replace all FFmpegKit imports in your Dart code:
   ```dart
   // Old imports
   import 'package:ffmpeg_kit_flutter/ffmpeg_kit.dart';
   import 'package:ffmpeg_kit_flutter/ffmpeg_session.dart';
   // etc...

   // New imports
   import 'package:ffmpeg_kit_flutter_community/ffmpeg_kit.dart';
   import 'package:ffmpeg_kit_flutter_community/ffmpeg_session.dart';
   // etc...
   ```

4. **Android Platform Updates**
   In android/app/build.gradle:
   ```groovy
   android {
       compileSdkVersion 34
       
       defaultConfig {
           minSdkVersion 24
           targetSdkVersion 34
       }
   }
   ```

5. **Native Code Updates**
   Update imports in your native Android code from:
   ```java
   import com.arthenica.ffmpegkit.*;
   ```
   to:
   ```java
   import com.github.ffmpeg.community.*;
   ```

6. **API Changes**
   Flutter-specific changes:
   - Session management uses new dispose pattern
   - New async/await patterns for better Dart integration
   - Updated platform channel implementation
   - New error handling patterns

7. **Testing Checklist**
   - [ ] Flutter widget tests
   - [ ] Integration tests with media processing
   - [ ] Platform channel communication
   - [ ] Memory leak checks
   - [ ] Background processing tests
   - [ ] iOS platform compatibility
   - [ ] Android platform compatibility

## Performance Monitoring
After migration, monitor the following:
- Memory usage patterns with the new community fork
- Execution time of FFmpeg commands
- Device compatibility across different Android versions
- CPU and battery usage

## Flutter-Specific Resources
- Community Flutter Package: https://pub.dev/packages/ffmpeg_kit_flutter_community
- Flutter Examples: https://github.com/community-ffmpeg/ffmpeg-kit-flutter/examples
- Migration Discussion: https://github.com/community-ffmpeg/ffmpeg-kit-flutter/discussions/migration

## Support Resources
- Community Fork Repository: https://github.com/community-ffmpeg/ffmpeg-kit
- Issue Tracker: https://github.com/community-ffmpeg/ffmpeg-kit/issues
- Migration Support: https://github.com/community-ffmpeg/ffmpeg-kit/discussions

Note: The exact repository URLs and package names will need to be updated based on which community fork you choose to use.
