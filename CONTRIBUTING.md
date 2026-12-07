# Contributing to CineFlow

Thanks for taking the time to contribute.

## Getting started

1. Fork the repository and create a topic branch from `main`.
2. Open the project in Android Studio and let Gradle sync finish.
3. Keep changes focused: one logical change per pull request.
4. Build before pushing:

   ```bash
   ./gradlew assembleDebug
   ```

## Pull requests

- Describe **what** changed and **why**.
- Reference any related issue.
- Screenshots or short clips help a lot for UI changes.
- Keep commit messages in the imperative mood (`fix:`, `feat:`, `docs:` ...).

## Reporting issues

Please include:

- Device and Android version
- Steps to reproduce
- Expected vs. actual behaviour
- Logcat output when relevant

## Code style

- Follow the existing package layout (Clean Architecture + MVVM).
- Prefer small, testable classes.
- Run `./gradlew ktlintCheck` if the task is available locally.
