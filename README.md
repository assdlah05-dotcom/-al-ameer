# AL AMEER — Android MVP

This is an early Android-installable wrapper for the Arabic RTL personal memory prototype.

## Build a test APK
1. Open the **Actions** tab in this GitHub repository.
2. Select **Build Android APK**.
3. Press **Run workflow** and confirm.
4. When the run completes, open it and download the `al-ameer-debug-apk` artifact.

The artifact is a debug APK for testing, not a signed Play Store release.

## Important current limitations
- This first build packages the existing web prototype; it is not yet the full intelligent assistant.
- Data is stored locally in browser storage and is not encrypted in this MVP.
- ChatGPT is not connected yet. No API key should be placed in this public repository or inside the APK.
- Automatic memory reasoning, encrypted database storage, secure AI connection, and native voice conversation are later development stages.
- Avoid entering highly sensitive information in this prototype.
