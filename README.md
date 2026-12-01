# Faseh (فصيح) – Release 2

**Graduation Project | Group 2 | King Saud University | 2026**

### Project Team

- Walah Alsaeed
- Joud Alzahrani
- Noura Alkathiri
- Tala Alsheail

### Supervised by

- Dr. Noura Alrossais
- Dr. Reem Algifari

## 1. Project Overview

Faseh is an interactive Arabic pronunciation learning application designed for children aged 5–13 and their parents. It uses AI-based pronunciation assessment to identify letters requiring practice and provides personalized listening and speaking exercises. The application also includes progress tracking, friend-based competitions, a reward store, leaderboards, notifications, and achievement certificates.

Faseh is an educational support tool and is not a substitute for professional speech and language assessment or therapy.



## 2. System Requirements

- A compatible physical Android smartphone or tablet.
- A stable internet connection for authentication, pronunciation assessment, progress synchronization, and interactive features.
- A working microphone for the placement assessment and speaking exercises.
- Speakers or headphones for listening exercises and pronunciation examples.
- A camera for scanning friends' QR codes (only required for QR-based friend addition).
- Notification permission, where requested, to receive alerts and invitations.
- Two Android devices are recommended when testing device pairing or real-time competitions between children.

The supplied APK can be installed and run directly on a compatible Android device. Flutter, Android Studio, an emulator, and Google Play Store publication are not required to run the APK.

## 3. Installation and Run Instructions

### 3.1 Download the Application

Download the Android executable file using the following link:

**APK File:** `G2_Faseh_Executable.apk`

**Download Link:** [Download Faseh APK](https://drive.google.com/file/d/17Vq3MyGbqqmD_IiiNUydkc7V0zdljiDf/view?usp=drivesdk)

### 3.2 Install the Application

1. Open the download link on an Android device.
2. Download the `G2_Faseh_Executable.apk` file.
3. Open the downloaded APK file.
4. If prompted, allow installation from unknown sources.
5. Select **Install**.
6. Once installation is complete, open the Faseh application.

### 3.3 Run the Application

1. Ensure that the device is connected to the internet.
2. Launch Faseh from the device's application menu.
3. Grant the required permissions when prompted.
4. Log in using the test credentials provided in Section 4.1, or create a new parent account.

**Note:** Evaluators can also create a new parent account directly through the application to test the registration process.
## 4. Login and Testing Information

### 4.1 Parent Access

A dedicated test account has been created for the evaluation committee to explore and test the application's features.

| Login Information | Credentials |
| --- | --- |
| **Email** | FasehKsu@gmail.com |
| **Password** | FasehKsu@1 |

**To access the application:**

1. Open the Faseh application.
2. Select **تسجيل الدخول (Login)**.
3. Enter the provided email address and password.
4. Press the login button to access the parent dashboard.
5. Select an existing child profile or create a new one to test the application's features.

**Note:** Evaluators can also create a new parent account directly through the application to test the registration process.

### 4.2 Child Access on the Same Device

1. From the parent dashboard, select **إضافة طفل** (Add Child).
2. Enter the child's required information, select a date of birth within the supported age range and a gender, and choose an avatar.
3. Save the child profile.
4. Select **الانتقال إلى وضع الطفل** (Switch to Child Mode).
5. Select the desired child profile to open the child home screen.
6. To return to parent mode on the parent's device, select the exit icon and enter the parent account password when prompted.

### 4.3 Child Access on a Separate Device (Device Pairing)

1. Install Faseh on both Android devices.
2. On the parent's device, sign in and select **الانتقال إلى وضع الطفل** (Switch to Child Mode).
3. Select the device-pairing icon beside the intended child's profile.
4. A temporary six-digit login code will be generated.
5. On the second device, open Faseh and navigate to the child login code screen.
6. Enter the generated code before it expires.
7. Upon successful verification, the child home screen should open on the second device.

Generate a new code if the previous code has expired. A child does not need a separate parent email and password to use device pairing.

## 5. Functional Testing Guide

The following scenarios cover the main features of the Release 2 application. The Arabic interface labels and detailed screenshots are available in the accompanying user guide.

### 5.1 Parent Features

| Feature | Testing Steps | Expected Result |
| --- | --- | --- |
| Registration and login | Register a test account, then sign in using the registered email and password. Try invalid credentials to test validation. | Valid credentials provide access to the parent dashboard; invalid input displays appropriate feedback. |
| Child profile management | Add a child, open the profile, edit the permitted information, and save the changes. Test deletion with a disposable profile. | The child profile appears in the dashboard; updates are saved; confirmed deletion removes the selected profile. |
| Progress monitoring | Open a child profile after completing learning activities. | The dashboard displays the child's mastered letters, practice streak, earned points, completed exercises, recent activity, and exercise/competition statistics. |
| Parent notifications | Open the bell icon after a relevant child achievement or event. | Available child-related notifications are displayed. |
| Parent account settings | Open the settings menu and test profile editing, password changes, and logout as appropriate. | Account settings are accessible and valid changes are saved. |
| Mode switching and pairing | Switch to a child profile, return to parent mode using the parent password, and pair a second device using a temporary code. | The appropriate interface opens after successful verification. |

### 5.2 Child Features

| Feature | Testing Steps | Expected Result |
| --- | --- | --- |
| Placement assessment | Open a new child profile, select **ابدأ الاختبار** (Start Assessment), and record all displayed words in a quiet environment. | The application evaluates pronunciation, shows per-letter results, identifies mastered letters, and recommends letters requiring practice at the appropriate starting level. |
| Personalized exercises | Open **التمارين** (Exercises) and select a recommended letter and its available level. | The appropriate listening and speaking exercises are displayed. The learning path includes Easy, Medium, and Hard levels. |
| Listening exercises | Play the target audio, select the matching answer, and complete all eight questions. | Feedback and a final result are displayed. At least 6 correct answers out of 8 are required to pass and unlock the corresponding speaking exercise. |
| Speaking exercises | Review the pronunciation guidance, listen to the example if needed, and record each displayed word. Complete all eight items and review the results. | The AI service returns pronunciation scores. Passing requires a score of at least 80% on at least 6 out of 8 words. |
| Level progression | Pass both listening and speaking exercises at the current level and continue through the remaining levels. | The next level becomes available. Passing both exercises at the Hard level completes mastery of the letter. |
| Child home screen | Return to the home screen after training. | The child's points, practice streak, ranking, daily goal, and recommended letters are available. |
| Friend system | Open **الأصدقاء** (Friends), add another child using their Faseh ID or QR code, and accept the request from the receiving profile. | Accepted friends appear in the friends list. |
| Practice Together | After both children complete their placement assessments, select an eligible friend, choose the exercise type, letter and available difficulty, send an invitation, and accept it on the second device. Both children indicate readiness and complete the challenge. | The competition displays participants' progress, final scores, outcome, and earned points. Winning alone does not guarantee exercise completion; the exercise passing criteria still apply. |
| Reward store | Open **متجر المكافآت** (Reward Store), select an avatar or background, purchase it using available points, and apply it from **مقتنياتي** (My Items). | The item appears among owned items, available points are deducted according to its price, and the selected customization is applied to the profile. |
| Leaderboard | Open **المتصدرون** (Leaderboard) and switch between Friends and Community rankings. | The child can view rankings and relevant points and streak information. |
| Child notifications | Open the bell icon and inspect available notifications following a friend request, invitation, or achievement. | Relevant alerts are displayed; push notification delivery depends on device and notification settings. |
| Achievement certificate | Complete mastery of all letters recommended for the child and open the certificate. | The achievement certificate is available to view, save as a PDF, and share. |

### 5.3 Important Testing Notes

- Use a newly created child profile to test the initial placement assessment.
- The placement assessment determines the recommended letters and appropriate starting levels. Available exercises may therefore differ between child profiles.
- The child must pass the listening exercise before unlocking its corresponding speaking exercise. Both exercises must be passed to complete a level.
- Use clear Arabic pronunciation and avoid background noise during recording. The displayed scores depend on the actual recorded audio and the AI assessment.
- For competition testing, use two eligible child profiles with completed placement assessments and an accepted friendship. Select a letter and exercise level available to the participants. A second Android device is recommended to allow both participants to interact independently.
- To test reward purchases, first earn enough available points for the selected item.
- Certificate testing requires completing the recommended learning journey; it may not be immediately available for a newly created child profile.

## 6. Backend Services and External Dependencies

Faseh relies on the following cloud-based services:

- **Firebase:** Used for user authentication, data storage, progress tracking, and notifications.
- **Google Cloud Run:** Hosts the FastAPI backend and the fine-tuned Wav2Vec2 model used for pronunciation assessment.

**No additional server installation or manual configuration is required by the evaluators when using the provided APK.**

An active internet connection is required for the application to function properly.
> **Note:** Due to the large size of the fine-tuned Wav2Vec2 model files, they are not included in the GitHub repository. Instead, the model is deployed and hosted on Google Cloud together with the FastAPI backend. The model is used by the application through the backend API.

## 7. Running the Source Code (Optional)

This section is intended for technical reviewers who wish to inspect or run the Flutter source code instead of using the supplied APK.

1. Install Flutter SDK (with a compatible Dart SDK), the Android SDK, and the required Android development tools.
2. Open the submitted `G2_Faseh_Software` folder, or clone the GitHub repository listed below.
3. In the Flutter project root (the folder containing `pubspec.yaml`), run:

   ```bash
   flutter doctor
   flutter pub get
   ```

4. Connect a physical Android device with USB debugging enabled, or start an Android emulator for source-code development.
5. List available devices and launch the application:

   ```bash
   flutter devices
   flutter run
   ```

6. If building an APK from the source code, run:

   ```bash
   flutter build apk --release
   ```

   The default Flutter release APK output is `build/app/outputs/flutter-apk/app-release.apk`.

The project must retain its required Firebase configuration and configured backend endpoint for online features to work. Access to deployed services must be maintained during evaluation. Do not include private server credentials, service-account keys, or signing secrets in publicly shared source code.

## 8. GitHub Repository

- Repository: https://github.com/JoudySaleh-IT/2026-GP2-G2
- If the repository is private, the evaluation committee must be granted access before attempting to open or clone it.

## 9. Troubleshooting

| Issue | Suggested Action |
| --- | --- |
| APK installation is blocked | Allow installation from the trusted file source in Android settings and retry. |
| APK cannot be installed | Confirm that the APK download is complete and the device is compatible. If a previous test build causes a signing conflict, back up any necessary local data before uninstalling that build. |
| Unable to register or sign in | Check internet connectivity and the entered information; use a valid test email and password. |
| Microphone does not work | Enable microphone permission in the Android app settings and try again. |
| Audio cannot be heard | Check media volume and device audio output. |
| Pronunciation assessment is unavailable | Check internet connectivity, microphone permissions, and backend service availability. Retry in a quiet environment. |
| Pairing code is invalid or expired | Generate a new six-digit code from the parent device and enter it promptly. |
| QR scanning does not work | Enable camera permission or use the friend's Faseh ID instead. |
| Competition is unavailable | Confirm both children have completed the placement assessment, accepted the friendship, and meet the eligibility requirements for the selected exercise. |
| Notifications are not received | Check app notification permissions, connectivity, and device notification settings. |


---




**Faseh — With every letter, a new achievement.**
