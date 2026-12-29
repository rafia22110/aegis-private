# Aegis Mirror for Android

[Project overview](../../README.md) · [Contribution guide](../../CONTRIBUTING.md)

This checkout builds `com.aegismirror.app`, version `0.4.0-udp-lab` (code 4). The launcher is [UdpLabActivity](app/src/main/java/com/aegismirror/app/UdpLabActivity.java). It offers a local self-test, a manual UDP exchange and a separate policy editor.

## Build on your computer

Install JDK 17, Gradle 8.11.1, Android SDK Platform 35 and Build Tools 35.0.0. Set `JAVA_HOME` and `ANDROID_HOME`. Use the installed Gradle, as this checkout has no wrapper. From the repository root run:

```sh
gradle -p apps/android --no-daemon :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

The first build downloads dependencies. The output is `apps/android/app/build/outputs/apk/debug/app-debug.apk`. Debug builds use a development key. Do not remove an existing installation to work around a different signing key.

## Run the self-test

1. Open `apps/android` in Android Studio and choose a disposable emulator running Android API 26 or newer.
2. Run the `app` module. Choose **בדיקה עצמית** on the first screen. No endpoint or VPN consent is required.
3. The [self-test](app/src/main/java/com/aegismirror/app/UdpSelfTest.java) checks DENY and ALLOW using loopback. A pass confirms the local exchange, not external connectivity or filtering of other apps.

## Interpret the other controls

| Action | Meaning |
| --- | --- |
| Evaluate a saved rule | The [local policy engine](app/src/main/java/com/aegismirror/app/LocalPolicy.java) evaluates the values you enter. It does not observe another app. |
| Run the manual test with DENY | Aegis stops its own probe before opening the outbound UDP socket. |
| Run the manual test with ALLOW | After consent and network checks, Aegis sends 16 unencrypted random bytes to a numeric IPv4 address and port you control. It expects the same bytes back. |
| Receive a timeout | A matching reply was not received. A timeout alone does not establish why. |

The [bound service](app/src/main/java/com/aegismirror/app/VpnPreparationService.java) checks permission and binds the test socket to a non-VPN network. It does not establish a VPN interface. Do not replace an essential VPN or enable always-on or lockdown for this experiment. See the [manual test design](../../docs/migration/android-udp-lab-0.4.md).

The [Android workflow](../../.github/workflows/android-build.yml) checks the debug build, JVM tests, lint and APK metadata. It does not run the emulator steps or produce a production-signed release.
