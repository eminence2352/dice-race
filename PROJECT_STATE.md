# Dice Race handoff

Saved October 5, 2026 (Asia/Dhaka). User asked to stop and continue tomorrow.

## Agreed requirements

- Flutter/Dart Android app for an SDP evaluation.
- One six-sided die; single-player and two-player modes.
- Accumulate points toward 30; count rolls for each player.
- In two-player mode, first to reach the target wins.
- Confirm before implementing: whether 30 or more wins versus exactly 30; whether two players alternate on the same phone. Both were proposed but not explicitly confirmed.
- Authentication: email/password, then Firebase email verification link before game access. User explicitly chose this instead of numeric OTP or passwordless sign-in.
- Free Firebase Spark plan. Cloudflare and Resend are no longer needed.

## Completed

## October 5 UI and database update

- User supplied two classroom photos as the visual reference for the whole app.
- Sources: `C:\Users\adibs\Downloads\WhatsApp Image 2026-10-05 at 11.16.15 AM.jpeg` and `C:\Users\adibs\Downloads\WhatsApp Image 2026-10-05 at 11.16.14 AM.jpeg`.
- Visible design: light background (exact hue obscured by projector/photo), purple primary action and Player 1 accents, coral/red Player 2 accents, rounded score cards/dice/buttons, minimal spacious layout, turn badge, target /30.
- Two-player reference has opposing sections, with Player 2 rotated 180 degrees toward a person across the phone. Confirm this interaction/layout before implementation.
- User requires Firebase as the database as well as authentication. Proposed database: Cloud Firestore for player profiles and game results. Exact stored fields still to be settled.
- Clarification: Firebase Authentication handles password checks and email verification; Firestore stores app data linked by Auth UID. Never store passwords in Firestore. Access rules should restrict each user to their own records and require verified email for game data.
- No UI or database implementation was started for this update; only planning notes updated.

## Completed setup

- Flutter project created directly in `F:\dice roll`.
- Android application ID and namespace: `com.adib.dicerace`; display name: Dice Race.
- Flutter 3.47.1 and Dart 3.13.1 installed at `F:\Development\Flutter`.
- Android SDK at `F:\Development\AndroidSDK`; Java comes from Android Studio.
- Installed Firebase CLI globally with npm and FlutterFire CLI 1.4.1 with Dart.
- FlutterFire executable: `F:\Development\PubCache\bin\flutterfire.bat` (not on PATH).
- Firebase CLI login succeeded. The user's trailing login error did not prevent access: `firebase.cmd projects:list --json` succeeded.
- Firebase project `dice-race-sdp-adib` is accessible.
- Registered Android Firebase app `1:355561466560:android:093e76bc79b6ee5060db25`.
- Generated `lib/firebase_options.dart`, `android/app/google-services.json`, and `firebase.json` using FlutterFire.
- Added firebase_core and firebase_auth and Android INTERNET permission.
- Added Firebase initialization before runApp in `lib/main.dart`.
- Pixel_6 emulator was started (emulator-5554).

## Verification and limitations

- Before Firebase configuration, debug APK built successfully, installed, and launched on the emulator.
- After Firebase initialization: flutter analyze passed and the existing starter widget test passed.
- The new Android build was still running when the user asked to stop. Interrupt requested; check its result/artifact on resumption. Runtime Firebase initialization is NOT yet verified.
- Flutter doctor reported unknown Android license status. Running flutter doctor --android-licenses reports that the new Android CLI no longer needs --licenses; initial build succeeded without license errors.
- Build logs include Java native-access and Firebase plugin Kotlin migration warnings; these did not fail the initial build.
- No login, verification, password reset, or dice game screens have been implemented. UI is still Flutter's generated counter starter.
- Email/Password provider enablement in Firebase Console has not been verified. Passwordless email-link provider should remain disabled.

## Next steps after user resumes

1. Confirm/build and launch the Firebase-initialized Android app.
2. Verify Email/Password provider is enabled.
3. Confirm outstanding game rules and implementation scope.
4. Implement sign-up/login, resend verification, refresh verification status before access, password reset, and logout.
5. Implement game modes, dice faces, scores, rolls, turns, win state, and restart.
6. Test actual email verification and game behavior on Android; prepare evaluation APK.

Keep all login authorization codes and private credentials out of project notes/source. Firebase CLI is already authenticated; do not ask the user to repeat login unless access actually fails.
