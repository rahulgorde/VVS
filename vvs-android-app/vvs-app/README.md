# Van Vasundhara Society - Android app (demo)

The society maintenance demo packaged as an Android app with Capacitor.
The app itself is www/index.html. Data is saved on each phone only.

## You need
- Node.js 22 or newer (check with: node -v)
- Android Studio (latest). It brings the Java 21 it needs.
  When it asks, install Android SDK 36. The app runs on Android 7.0 (API 24) and newer.

## Build the APK
1. Open a terminal in this folder and run:  npm install
2. Run:  npx cap sync android
3. Run:  npx cap open android   (Android Studio opens; wait for the Gradle sync to finish)
4. In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s)
5. The file is android/app/build/outputs/apk/debug/app-debug.apk
   Copy it to your phone and install it (allow "install unknown apps" if asked).
   Or connect a phone with USB debugging on and press the green Run button.

## Change the app later
Edit www/index.html, then run:  npx cap sync android  and build again.

## Demo sign-in
Treasurer 9000000001, Secretary 9000000002, Chairman 9000000003,
owners 9000000101 to 9000000106. The OTP is 123456.

## Before real use
Sign-in is a demo and each phone keeps its own data. A real rollout needs a server,
a database and Firebase OTP so every resident sees the same bills and payments.

## Get the APK without installing anything (GitHub)
1. Make a free account at github.com and create a new repository (private is fine).
2. On the repository page choose Add file > Upload files. Drag in everything inside this
   folder, including the hidden .github folder, and commit.
3. Open the Actions tab, choose "Build APK", and press Run workflow. Wait 5 to 10 minutes.
4. Open the finished run, download "van-vasundhara-apk" under Artifacts, unzip it, and copy
   app-debug.apk to your phone. Tap it to install (allow installing unknown apps if asked).
This is a debug build for testing. A release build for sharing widely needs a signing key.
