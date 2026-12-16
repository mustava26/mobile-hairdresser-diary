# Mobile Hairdresser Diary

An Android appointment and business-management app for a mobile hairdresser.

## Project status

Initial project scaffold. The first milestone is a successful cloud build of a debug APK using GitHub Actions. Customer records, appointments, service pricing, mileage, reports and backups will be added incrementally.

## Development approach

- Android app: Kotlin
- UI: Jetpack Compose
- Local persistence: Room / SQLite (planned)
- Cloud build: GitHub Actions
- Development workstation: Linux Mint
- Target devices: Samsung Galaxy S22 Ultra and S23 Ultra

## Build

The GitHub Actions workflow builds the debug APK on every push to `main`, and can also be started manually from the Actions tab.

After a successful run:
1. Open the repository's **Actions** tab.
2. Select the latest **Android APK** workflow run.
3. Under **Artifacts**, download `mobile-hairdresser-diary-debug`.
4. Extract the ZIP to obtain `app-debug.apk`.
5. Transfer the APK to the phone and install it. Android may ask you to allow installation from that file manager/browser.

## Package

Application ID: `uk.co.mobilehairdresser.diary`

## Important

The first build is a starter shell only. It does not yet store customer or appointment data. Those features will be added in subsequent milestones.
