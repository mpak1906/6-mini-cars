6 MINI CARS - APK BUILD FROM AN ANDROID PHONE (NO PC)

This folder includes a GitHub Actions workflow that builds the APK in the cloud.

1. In Chrome, sign in to GitHub and create a new repository named 6-mini-cars.
2. Upload the CONTENTS of this project folder to the repository (not the outer ZIP file).
   Keep the .github/workflows/build-apk.yml file and its folder structure.
3. Open the repository's Actions tab.
4. Select "Build 6 MINI CARS APK" and tap "Run workflow" (if it has not started automatically).
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run and download the "6-mini-cars-apk" artifact.
7. Extract the downloaded artifact ZIP. It contains app-debug.apk.
8. Tap app-debug.apk on your phone to install. Android may ask you to allow installs from Chrome/Files; only enable this for the file you downloaded from your own build.

The APK is a debug build for testing, not a Play Store release. Never share GitHub passwords or verification codes.
