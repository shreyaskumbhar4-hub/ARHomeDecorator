# AR Home Decorator

An Android app that lets people decorate their own home and check the design virtually before buying or painting.

## Features (current progress)

- Camera permission flow with a clear "Allow camera" step
- Live AR camera view using Google ARCore
- Automatic detection of floors and walls (plane detection)

## Planned features

- Furniture placement: place, move, rotate, scale and remove 3D models
- Wall colour from a colour wheel, and built-in wall patterns
- Finger eraser on the wall area, with undo
- Automatic wall detection, with a manual four-corner fallback
- Automatic room save on the phone, with reopen
- Demo mode without sign-in
- Google sign-in for cloud backup, importing wall images, and exporting pictures
- Snapshot and share, scale check, lighting-matched furniture, and a small catalogue

## Requirements

- Android Studio (latest stable version)
- Android 7.0 (API 24) or later
- A phone on Google's ARCore supported-devices list
- Google Play Services for AR installed on the phone

## Setup

1. Clone the repository:
   git clone https://github.com/shreyaskumbhar4-hub/ARHomeDecorator.git
2. Open the project in Android Studio.
3. Let Gradle sync finish.
4. Connect an ARCore-supported Android phone with USB debugging on.
5. Click **Run**.

## Tech stack

- Kotlin and Jetpack Compose
- Google ARCore
- Firebase (Authentication, Cloud Firestore, Cloud Storage), planned
- Blender and .glb 3D models, planned

## Project status

This is a final-year project in progress. Work is tracked in the commit history.

## Author

Shreyas Kumbhar