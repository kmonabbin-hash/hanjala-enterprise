# Hanjala Enterprise v11 — combined project + APK build workflow

This ZIP contains the v10 Flutter source and a GitHub Actions workflow that generates the Android platform scaffolding, runs Flutter package resolution and static analysis, and attempts a release APK build. The APK is **not included** because Flutter/Android SDK is not installed in the authoring environment and the build was not executed here.

## Build on your own computer
1. Install Flutter stable and Android Studio/Android SDK; accept licenses (`flutter doctor --android-licenses`).
2. Extract ZIP, open terminal in this folder.
3. Run `flutter create . --platforms android --org com.hanjala.enterprise` (this generates Android project files).
4. Run `flutter pub get`, then `flutter analyze`.
5. Build: `flutter build apk --release`.
6. APK location: `build/app/outputs/flutter-apk/app-release.apk`.

## Build APK using GitHub Actions
1. Create a GitHub repository and upload/push the extracted project files to the `main` branch.
2. Open repository → **Actions** → **Build Android APK**. The workflow also runs automatically on pushes to `main`/`master`.
3. Wait for workflow completion. Open the run → **Artifacts** → download `hanjala-enterprise-release-apk`.
4. Extract the artifact ZIP; install the APK on your Android phone (allow install from the file manager if prompted).

## Important
- Workflow uses Flutter stable and Android tooling on GitHub-hosted runners; dependency or source errors may still cause it to fail. No successful APK build is claimed until a workflow run passes.
- The app's PIN is currently stored in SharedPreferences without encryption; it is a convenience lock, not strong security.
- Backup JSON does not package local product image files (see v7 notes).
- Validate sales, stock, due balances, supplier transactions, cash ledger, PDF, barcode and restore flows on a real device before using it for business records.
