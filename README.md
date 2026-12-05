# GharBell – Smart Home Assistant (Native Android)

Offline-first native Android application built with **Kotlin**, **Jetpack Compose**, **Material 3**, **Room Database**, **Navigation Compose**, **DataStore**, and **MVVM Architecture**.

## Project Structure

```text
GharBell/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── README.md
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/gharbell/app/
        │   ├── GharBellApplication.kt
        │   ├── MainActivity.kt
        │   ├── data/
        │   │   ├── AppModels.kt
        │   │   ├── AppPreferences.kt
        │   │   └── AppStrings.kt
        │   ├── database/
        │   │   ├── HouseholdItem.kt
        │   │   ├── ShoppingItem.kt
        │   │   ├── HouseholdDao.kt
        │   │   ├── ShoppingDao.kt
        │   │   └── GharBellDatabase.kt
        │   ├── repository/
        │   │   └── GharBellRepository.kt
        │   ├── viewmodel/
        │   │   └── GharBellViewModel.kt
        │   ├── components/
        │   │   └── GharBellComponents.kt
        │   ├── navigation/
        │   │   └── GharBellNavGraph.kt
        │   └── ui/
        │       ├── HomeDashboardScreen.kt
        │       ├── AddEditItemScreen.kt
        │       ├── StockManagerScreen.kt
        │       ├── ShoppingListScreen.kt
        │       ├── SettingsScreen.kt
        │       └── theme/
        │           ├── Color.kt
        │           ├── Type.kt
        │           └── Theme.kt
        └── res/
            ├── drawable/
            │   ├── ic_launcher_background.xml
            │   └── ic_launcher_foreground.xml
            ├── mipmap-anydpi-v26/
            │   ├── ic_launcher.xml
            │   └── ic_launcher_round.xml
            └── values/
                ├── colors.xml
                ├── strings.xml
                └── themes.xml
```

## How to Build and Install the APK

1. **Extract** `GharBell-Android-Studio.zip` to a folder on your computer.
2. **Open in Android Studio** (Ladybug 2024.2+ recommended with JDK 17):
   - Choose **File → Open** and select the `GharBell` folder.
   - Wait for Gradle Sync to finish downloading the free AndroidX, Compose, Room, and DataStore dependencies.
3. **Run on an Android Device or Emulator**:
   - Connect your Android phone via USB with **USB Debugging** enabled (or start an AVD emulator) and click **Run (Shift+F10)**.
4. **Build an Installable APK**:
   - In Android Studio, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   - Locate the generated APK at `app/build/outputs/apk/debug/app-debug.apk`.
   - Transfer `app-debug.apk` to your Android phone and tap it to install (or run `adb install app/build/outputs/apk/debug/app-debug.apk`).
