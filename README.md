# SMC SAHAYAK – Assam v0.2 (Android starter)

## Open the project
1. Install the latest stable Android Studio.
2. Install Android SDK Platform 35 and JDK 17.
3. Extract this ZIP.
4. Android Studio > Open > choose this folder.
5. Wait for Gradle sync, then Run on an emulator or Android phone.
6. To create an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).

## What's included
- Native Kotlin + Jetpack Compose Android starter
- Branding: SMC SAHAYAK – Assam
- Cachar District pilot identity
- Public information access (no sign-in for reading)
- Searchable local resource library
- SMC responsibilities, SDP, meetings, monitoring, RTE/policies, safety, schemes, annual calendar and district updates placeholder
- Source/status metadata on resource pages
- Implementation specification and administrator portal specification
- Firestore security-rules template for future backend work

## What is not live yet
- The app currently uses sample content bundled in the app.
- Assamese/Bengali selector is a UI placeholder; the displayed content remains English.
- District updates are not connected to a live feed.
- There is no live backend, admin login, admin portal, cloud sync, push notification or document-upload service.
- Firestore rules are a starting template only; custom claims, Storage rules, server-side validation and security testing are still required.
- This source has not been compiled or tested on a physical device in this environment.

## Production requirements
Follow IMPLEMENTATION_SPEC.md and ADMIN_PORTAL_SPEC.md. Obtain authority to publish, verify official source documents, review translations, configure backend under the responsible organisation, test access rules, backups, offline sync and privacy controls before public launch.

This is an independent prototype, not an official Government of Assam application.
