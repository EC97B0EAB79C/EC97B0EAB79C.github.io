---
title: Build and Sign an APK
---
## Build

Build a release APK:
```bash
./gradlew assembleRelease
```

Build a debug APK:
```bash
./gradlew assembleDebug
```

| Build               | Output                                                 |
|:------------------- |:------------------------------------------------------ |
| Release, not signed | `app/build/outputs/apk/release/app-release-unsigned.apk` |
| Release, signed     | `app/build/outputs/apk/release/app-release.apk`        |
| Debug               | `app/build/outputs/apk/debug/app-debug.apk`            |

## Create a Keystore

```bash
keytool -genkey -v -keystore my-release-key.keystore -alias my-alias -keyalg RSA -keysize 2048 -validity 10000
```

Then sign the APK by hand or with Gradle.

## Sign by Hand

`zipalign` and `apksigner` are in `build-tools/<version>/` of the Android SDK.

Run `zipalign` before `apksigner`, because a change after the signature makes the signature invalid.

1. Align the APK:
   ```bash
   zipalign -p -f 4 app-release-unsigned.apk app-release-aligned.apk
   ```
2. Sign the APK:
   ```bash
   apksigner sign --ks my-release-key.keystore --ks-key-alias my-alias --out app-release.apk app-release-aligned.apk
   ```
3. Verify the APK:
   ```bash
   apksigner verify app-release.apk
   ```

## Sign with Gradle

1. Add these properties to `~/.gradle/gradle.properties`. Keep this file out of the repository, because it has the passwords.
   ```properties
   MY_KEY_ALIAS=your_key_alias
   MY_STORE_FILE=path/to/your/keystore.jks
   MY_RELEASE_STORE_PASSWORD=keystore_password
   MY_RELEASE_KEY_PASSWORD=key_password
   ```
2. Add the signing config to `build.gradle`. Without the properties, Gradle builds an unsigned APK.
   ```groovy
   android {
       ...
       signingConfigs {
           release {
               if (project.hasProperty('MY_STORE_FILE')) {
                   storeFile file(project.MY_STORE_FILE)
                   storePassword project.MY_RELEASE_STORE_PASSWORD
                   keyAlias project.MY_KEY_ALIAS
                   keyPassword project.MY_RELEASE_KEY_PASSWORD
               }
           }
       }
       buildTypes {
           release {
               if (project.hasProperty('MY_STORE_FILE')) {
                   signingConfig signingConfigs.release
               }
               ...
           }
       }
   }
   ```
3. Build the release APK:
   ```bash
   ./gradlew assembleRelease
   ```
