# CoMemo — Android Programming Learning App

CoMemo is an Android application developed as an individual BEng Software Engineering project. It was designed to help learners engage with introductory Java programming through structured learning content and interactive quizzes.

> **Project context:** This repository contains the original application source code and a newly written technical overview. The original university dissertation/report is intentionally not included.

## Features represented in the source

- User onboarding and navigation
- Account registration, login and password-reset flows
- Firebase-backed user data and authentication
- Profile details and profile-image handling
- Learning content screens
- Java programming quiz flow and completion screen
- Bottom-navigation structure for the main application areas

The community area is represented in the application navigation/source, but the original project documentation records that the wider community functionality was not fully implemented.

## Technology

- Java
- Android XML layouts and resources
- Android Studio / Gradle
- Firebase Authentication
- Firebase Realtime Database
- Firebase Storage
- AndroidX Navigation, AppCompat and Material Components
- Glide for image loading

## Repository layout

```text
app/
  src/
    main/
      java/       Application activities, fragments and models
      res/        XML layouts, drawables, navigation and values
      AndroidManifest.xml
    test/         Unit-test scaffold
    androidTest/  Instrumented-test scaffold
docs/
  DEVELOPMENT.md  Project lifecycle, methods and engineering decisions
  ARCHITECTURE.md High-level architecture and data responsibilities
  TESTING.md      Verification and validation approach
```

## Getting started

1. Install Android Studio and a compatible JDK.
2. Clone this repository and open the project in Android Studio.
3. Create or configure a Firebase project for the Android application.
4. Register the Android application using the package name in `app/build.gradle`.
5. Download the Firebase configuration file and place it at `app/google-services.json`.
6. Configure Firebase Authentication, Realtime Database and Storage according to the services used by the app.
7. Sync Gradle, then build and run on an emulator or Android device.

The Firebase configuration file is deliberately excluded from this repository. Do not commit private keys, service-account credentials, local configuration or production user data.

## Project status and limitations

This is a preserved academic project, not a currently maintained production application. Its Android and Firebase dependencies are from the original development period and may require compatibility updates before it builds with a modern Android toolchain. The repository does not claim that the current source has been rebuilt or re-tested on a current SDK.

See [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/TESTING.md`](docs/TESTING.md) for the project methods and technical context.

## Authorship

Original application developed by Marvi Santos as an individual university software engineering project (2021–2022). This repository documentation was written separately to explain the work for a professional portfolio.