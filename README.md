# Sheru Bhai Billionaire – Android WebView wrapper

This Android Studio project wraps the live Blogger game at:
https://sherubhaigame007.blogspot.com/

## App settings
- App name: Sheru Bhai Billionaire
- Package: com.sherubhai.billionaire
- Portrait orientation
- Full-screen WebView
- JavaScript, DOM storage and cookies enabled
- Android back button navigates within the game

## Build an APK with GitHub Actions (cloud build)
1. Create a new GitHub repository (for example `sheru-bhai-billionaire-android`).
2. Extract this ZIP and upload/push the **contents of this folder** to the repository root.
3. Ensure the workflow file `.github/workflows/build.yml` is included.
4. Open the repository on GitHub and select the **Actions** tab.
5. If prompted, enable GitHub Actions for the repository.
6. The workflow runs automatically after a push to `main` or `master`. You can also select
   **Build Sheru Bhai Billionaire APK** and click **Run workflow**.
7. When the run finishes successfully, open the run, scroll to **Artifacts**, and download
   `SheruBhaiBillionaire-debug-apk`. It contains `app-debug.apk`.

## Important
- This is a WebView wrapper: the phone needs internet access to load the live Blogger game.
- The APK is a debug APK for testing and sideloading, not a signed release APK for Play Store.
- The website's game code, Firebase settings, ad configuration and ranking service remain hosted
  on the website.
- Test on a real Android phone before distributing.
