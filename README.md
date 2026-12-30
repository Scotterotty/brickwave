# Brickwave

A block puzzle game for Android. Drag shapes onto an 8×8 grid, fill rows or columns to clear them, build streaks, and survive rising levels with trickier shapes and falling stones.

Two modes: Classic, and Power-ups, where every 5th streak step earns a hammer, shape swap or bomb.

The game is a single web page (`app/src/main/assets/index.html`) shown in a full-screen WebView.

## Get the APK

Every push to `main` builds a debug-signed APK and attaches it to a new entry under **Releases**.

## Build locally

Open the folder in Android Studio, or run `gradle assembleDebug` with Gradle 8.7 and JDK 17.
