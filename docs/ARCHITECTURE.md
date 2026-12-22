# System architecture

## Overview

CoMemo follows a client-and-cloud-services structure:

```text
Android application
(Java Activities / Fragments)
          |
          +---- XML layouts and Android resources
          |
          +---- Firebase Authentication
          |
          +---- Firebase Realtime Database
          |
          +---- Firebase Storage
```

The Android client owns the presentation and interaction flow. Activities and Fragments coordinate screens and user actions; XML resources define layouts and visual assets. Firebase provides hosted identity, data and file-storage capabilities rather than requiring a custom application server.

## Main application responsibilities

| Area | Source components | Responsibility |
|---|---|---|
| Launch and onboarding | `SplashScreen`, `IntroActivity`, `Adapters/IntroAdapter` | Initial launch and introductory screens |
| Identity | `Login`, `RegisterUser`, `ForgotPassword` | Sign-in, registration and password-reset flows |
| Main navigation | `Home`, `CommunityPlatform` | Main application navigation containers |
| Learning | `HomeFragment`, `LearningFragment` | Learning-area screens and content navigation |
| Quiz | `QuizFragment`, `CompleteFragment`, `Question` | Quiz interaction, question model and completion UI |
| Profile | `ProfileActivity`, `User` | User profile information and profile image handling |

## Data and service responsibilities

- **Firebase Authentication** handles account identity and authentication flows.
- **Firebase Realtime Database** stores application/user and learning-related data used by the client.
- **Firebase Storage** supports user-uploaded image assets.
- **Glide** is included for image loading.

The exact data schema and Firebase security rules are environment-specific and are not included in this public repository. Configure and review rules independently before connecting any live Firebase project.

## Security and configuration

The original Firebase configuration file has been excluded from this repository. A developer must supply their own `app/google-services.json` and configure Firebase services. Never commit service-account keys, credentials, user records or private configuration files.

The source reflects an academic prototype and should undergo a modern security review before any production use, including authentication-flow review, database/storage rules review, dependency updates and privacy assessment.