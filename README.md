# AssistLauncher

Configure what Android launches when you invoke the system assistant.

AssistLauncher receives Android's `android.intent.action.ASSIST` invocation and lets you choose an installed app or a publicly exported activity to launch.

![AssistLauncher icon](assets/assistlauncher-icon-source.png)

> **Status: early/test release — version 1.1.1.** Source files are being published; a clean build and device-level validation have not been independently verified.

## Features

- Select an installed application to launch from the assistant gesture.
- Browse an application's exported activities through a visual selector.
- Save the selected action locally.
- Request the `ROLE_ASSISTANT` role on Android 10 and newer, with settings fallbacks for device-specific behavior.
- No account, network connection, or permanently running background service is required for the core workflow.

## Requirements

- Android 8.0 (API 26) or newer.
- Android Studio with Android Gradle Plugin 8.7.3.
- JDK 17, Android SDK 35 and Gradle 8.9.

## Open and build

1. Clone or download this repository.
2. Open the project folder in Android Studio.
3. Allow Gradle sync to finish.
4. Connect a device or start an emulator.
5. Build and run the `app` configuration.

The repository currently includes Gradle wrapper properties but not the wrapper scripts/JAR. Android Studio can use the configured Gradle 8.9 distribution; alternatively generate wrapper files from a local Gradle 8.9 installation.

## Compatibility and limitations

- Android 10+ supports requesting `ROLE_ASSISTANT`. Settings screens and assistant behavior vary by manufacturer.
- Android 8 and 9 use assistant settings available on the device.
- Only exported or otherwise accessible activities can be started. Private activities cannot be launched.
- Some exported activities require extras, URI, MIME type, permissions, or a preceding workflow. Listing an activity does not guarantee it can launch without those parameters.

## Package visibility

The app declares `QUERY_ALL_PACKAGES` to discover installed applications on Android 11+. Google Play distribution is subject to Play's package-visibility policy and may require a valid declaration and review.

## Project configuration

| Setting | Value |
|---|---|
| Application ID | `com.example.assistlauncher` |
| Minimum SDK | Android 8.0 (API 26) |
| Compile SDK | 35 |
| Target SDK | 35 |
| Version name | 1.1.1 |
| Version code | 3 |

## Feedback

Include the device model, Android version, reproduction steps, and relevant Logcat output (with personal data removed).

## License

No open-source license has been added. Until one is selected, the source remains under default copyright rules; do not assume permission to redistribute or modify it.