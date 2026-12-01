# WE · Where Events Come Alive

**Everyone takes photos at an event. Almost nobody gets the ones they're actually in.** WE is a cross-platform Flutter app where a host creates an event, adds the people who were there, and assigns each photo to the people in it. Everyone ends up with their own pictures, without a 400-photo group album to scroll.

Flutter · Dart · Firebase Auth · Provider · iOS, Android, web and desktop from one codebase

---

## The problem

After a wedding, a trip or a team offsite, photos end up scattered across phones and one giant shared album. Guests have to scroll through hundreds of pictures to find the five they're in, so most never do. The host has the photos and knows who's in them, but there's no easy way to hand them out.

## The approach

Put the host in charge of distribution. The host knows who is in each photo, so the app makes **assigning** fast instead of making every guest **search**.

## Core flow

1. **Create an event** and add its members.
2. **Pick photos** from the device library.
3. **Assign** each photo to the member who is in it.
4. **Review** what was assigned before sharing.

## Design decisions

**Optimize the host's job, not the guest's.** One person doing a few minutes of assigning saves every guest from searching. All the effort in the UI goes into making assignment quick: select a member, tap photos, done.

**Prevent mistakes at the moment they happen.** The app keeps track of which photos are already assigned and stops a photo from being assigned twice, with an inline message instead of a silent failure or a cleanup step later.

**Review before it counts.** A dedicated review screen lets the host check the result before anyone sees it. Sending someone the wrong photo is a social mistake, not just a UI one.

**Sign-in that matches the platform.** Email, Google and Sign in with Apple, so people use whatever their phone already trusts.

**One codebase, every platform.** Flutter lets the same app run on iOS, Android, web and desktop, which matters for a product where every guest brings a different phone.

## Features

- **Authentication.** Email sign up, login and password reset, plus Google and Apple sign-in (Firebase Auth).
- **Events.** Create events, view details and manage members.
- **Photo assignment.** Pick photos and assign them to specific members, with duplicate-assignment protection.
- **Photo review.** Check assigned photos before they go out.
- **Profile and settings.** Account editing, notifications, language, FAQ, help and support, and about screens.

## Architecture

```mermaid
flowchart LR
  Screens[Screens<br/>lib/screens] --> Provider[AuthProvider<br/>state]
  Provider --> Service[AuthService]
  Service --> Firebase[(Firebase Auth)]
  Screens --> Device[Device APIs<br/>camera, photo library, share]
  Screens --> Theme[AppTheme]
```

State lives in a `Provider` (`providers/auth_provider.dart`). Firebase calls are wrapped in a service (`services/auth_service.dart`), so screens never talk to Firebase directly. The theme is defined once in `theme/app_theme.dart`.

## Built with

| Area | Tools |
|---|---|
| Framework | Flutter, Dart (iOS, Android, web, desktop) |
| Backend | Firebase Core, Firebase Auth, Google Sign-In, Sign in with Apple |
| State | Provider |
| Device | camera, image_picker, photo_manager, share_plus, url_launcher |
| Storage | flutter_secure_storage, shared_preferences |

## Structure

```
lib/
  main.dart
  providers/auth_provider.dart   # auth state (Provider)
  services/auth_service.dart     # Firebase auth calls
  theme/app_theme.dart           # app-wide theme
  screens/
    auth/                        # login, signup, forgot password
    home_screen.dart
    create_event_screen.dart
    event_details_screen.dart
    event_members_screen.dart
    photo_assignment_screen.dart
    photo_review_screen.dart
    profile_screen.dart ...
```

## Run locally

```bash
flutter pub get
flutter run
```

You'll need your own Firebase project. Run `flutterfire configure` to generate `firebase_options.dart` for it.

## What I'd do next

- Move events and assignments to Cloud Firestore and photos to Firebase Storage, so assignments sync across devices.
- Suggest who is in each photo with on-device face grouping, so the host confirms instead of assigning from scratch.
- Let guests open their photos from a link without installing the app.

---

Designed and built by **[Kiran Chand Yellamelli](https://github.com/KiranChandY)**, design engineer · [Portfolio](https://kiranchandy.framer.website) · [LinkedIn](https://www.linkedin.com/in/kiran-chandy/)
