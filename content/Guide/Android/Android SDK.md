---
title: Install the Android SDK
---
These steps install the Android SDK without Android Studio, on Arch Linux and CachyOS. The SDK is in `~/Android/Sdk`.

## Packages

1. Install a JDK and `unzip`:
   ```bash
   sudo pacman -S jdk21-openjdk unzip
   ```
2. Check the version of Java:
   ```bash
   java -version
   ```
3. If the command shows an older version, select JDK 21:
   ```bash
   sudo archlinux-java set java-21-openjdk
   ```

Get `adb` and `fastboot` from `platform-tools` of the SDK, not from the package `android-tools`. Then you have only one version of `adb`. Two versions can stop the server of each other.

If `adb devices` shows `no permissions`, install the USB rules:
```bash
sudo pacman -S android-udev
```

## Command-line Tools

1. Go to [Command line tools only](https://developer.android.com/studio#command-line-tools-only) and download the Linux file to `~/Downloads`.
2. Unzip the file, and move the folder to `latest`:
   ```bash
   mkdir -p ~/Android/Sdk/cmdline-tools
   unzip ~/Downloads/commandlinetools-linux*_latest.zip -d ~/Android/Sdk/cmdline-tools
   mv ~/Android/Sdk/cmdline-tools/cmdline-tools ~/Android/Sdk/cmdline-tools/latest
   ```

The tools must be in `<sdk>/cmdline-tools/latest/bin`. With this path, they find the SDK folder.

## Install the SDK Packages

1. Show the packages:
   ```bash
   ~/Android/Sdk/cmdline-tools/latest/bin/sdkmanager --list
   ```
2. Install the platform tools, a platform, the build tools, and the NDK:
   ```bash
   ~/Android/Sdk/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;37.0.0" "ndk;30.0.16248370"
   ```
3. Later, update all installed packages:
   ```bash
   ~/Android/Sdk/cmdline-tools/latest/bin/sdkmanager --update
   ```

- Select the platform that agrees with the `compileSdk` of your app. The list can have newer versions.
- You need the NDK only for C++ code. Gradle has its own default NDK version. To use a different one, set `ndkVersion` in the app module.
- Older versions of the tools need `sdkmanager --licenses` to accept the licenses. Version 24.0 says that this option is no longer needed.

## The `android` Command

Since version 24.0 of the command-line tools, `sdkmanager` is deprecated. It still runs, and it gives the work to the new command `android`, in the same folder. The new command writes package names with `/`.

| `sdkmanager`                        | `android`                                 |
|:----------------------------------- |:----------------------------------------- |
| `sdkmanager --list`                 | `android sdk list --all`                  |
| `sdkmanager "platforms;android-36"` | `android sdk install platforms/android-36` |
| `sdkmanager --update`               | `android sdk update`                      |

The `android` command sends usage data to Google. The option `--no-metrics` stops this.

## Environment Variables

Set `ANDROID_HOME` and add the tools to `PATH`. Use the part for your shell.

### bash

1. Add these lines to `~/.bashrc`:
   ```bash
   export ANDROID_HOME="$HOME/Android/Sdk"
   export PATH="$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH"
   ```
2. Read the file again:
   ```bash
   source ~/.bashrc
   ```

### fish

Run these commands one time. [[Guide/Linux/Fish|fish]] keeps the values.
```fish
set -Ux ANDROID_HOME $HOME/Android/Sdk
fish_add_path $ANDROID_HOME/cmdline-tools/latest/bin $ANDROID_HOME/platform-tools
```

### Check

```bash
sdkmanager --version
adb --version
```
