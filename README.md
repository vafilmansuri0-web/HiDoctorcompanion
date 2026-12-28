# Hi Doctor Companion (prototype)

Android Studio starter project for a no-API-key helper.

## Capabilities
- Collects text exposed by Android Accessibility from the active screen.
- Shares captured lesson/question text to ChatGPT using Android's share chooser.
- Provides a persistent notification action to insert copied text into the currently focused text field.
- Leaves answer review and final submission to the user.

## Limitations
- It does not access your ChatGPT account programmatically or call ChatGPT in the background.
- It cannot guarantee Hi Doctor exposes all lesson text to Accessibility.
- It does not auto-submit quizzes, bypass timers, app restrictions, or assessment controls.
- Automatic next-lesson navigation is not implemented in this prototype.

## Build
1. Install Android Studio on a computer.
2. Open this folder as an existing Gradle project.
3. Let Gradle sync and install Android SDK Platform 35 if prompted.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the debug APK on your Android phone.
6. Open the helper and enable its Accessibility service in Android Settings.

Accessibility permission is powerful. Enable it only for this helper and disable it when not in use. The app stores the latest captured screen text locally in its private app preferences.

## Workflow
1. Open a question or reflection in Hi Doctor and wait for capture.
2. Open Hi Doctor Companion and tap "Send captured lesson to ChatGPT".
3. Choose ChatGPT in the Android share sheet.
4. Review ChatGPT's answer and copy it.
5. Return to Hi Doctor and tap inside the answer field.
6. Tap "Insert clipboard answer" in the helper notification.
7. Review the inserted answer and submit it yourself.

This is source code, not a signed or prebuilt APK.
