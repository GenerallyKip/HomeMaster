# HomeMaster 1.0 — Android Studio source project

Black-and-green starter app for TCL 43S5K and Euroken EK 6305.

## Included
- Dashboard with TV and Bluetooth woofer sections.
- Launches the Google TV app for its built-in TV remote.
- Opens Android Bluetooth settings for pairing the Euroken.
- Phone media volume slider.
- Previous / play-pause / next media-key commands to the active phone media player (Bluetooth AVRCP behavior depends on the woofer/player).
- Optional media notification reader for basic Now Playing title/text. User must explicitly enable HomeMaster under Android Settings > Notification access.

## Important boundaries
- This is an Android Studio source project, not a compiled APK.
- The app does not implement the proprietary/secure Android TV Remote v2 protocol directly. TV buttons are handled by the Google TV app.
- It cannot guarantee Bluetooth connection or woofer bass/treble control; those depend on the woofer's supported Bluetooth profile and Android routing.
- Now Playing reads notifications from phone media apps, not the TV's internal streaming apps. It may not show data for apps that do not publish media notifications.
- Local TV remote use needs phone and TV on the same local network. If the phone itself is providing the hotspot, hotspot/client isolation and Android device behavior can prevent discovery; test on your particular phone.
- No remote-from-away feature is included. That requires always-on home internet and an always-on relay device or a supported cloud integration.

## Build APK
1. Install Android Studio on a computer (JDK 17 recommended).
2. Open this project folder and allow Gradle sync.
3. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Transfer the generated APK from app/build/outputs/apk/debug/ to your Android phone.
5. Install it. If Android asks, allow installation from the app used to open the APK.

## Set up
1. Install/update the Google TV app on the phone.
2. Put the TV and phone on the same Wi-Fi network, then open HomeMaster > TCL TV > Open TV Remote. In Google TV, open Remote, select the TV and enter the pairing code shown on the TV.
3. Pair Euroken EK 6305 in Android Bluetooth settings. Ensure media audio is enabled for the paired device.
4. Play audio on the phone. Use HomeMaster's media buttons and volume slider.
5. To try Now Playing, enable HomeMaster under Android Settings > Notification access, then play media again.

## Next engineering milestone
For an integrated in-app TV remote, implement and test Android TV Remote v2 pairing/TLS protocol against the actual TCL firmware. Confirm exact TV OS/firmware and test on the target local network before claiming compatibility.


## Build in GitHub Actions (no Android Studio computer needed)
This project includes `.github/workflows/build-apk.yml`.
1. Create a new GitHub repository and upload/push the contents of this project to its `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build HomeMaster APK** and choose **Run workflow** (or let the push trigger it).
4. Open the completed workflow run and download the **HomeMaster-debug-APK** artifact.
5. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

The resulting debug APK is suitable for personal testing. It is not a Play Store release build and is not signed with a personal release key.
