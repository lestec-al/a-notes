# ANotes - Android & PC Apps

<img title="Android version screenshots"
src="https://github.com/lestec-al/a-notes/raw/main/screenshots_android.png"/>

<img title="PC version screenshots"
src="https://github.com/lestec-al/a-notes/raw/main/screenshots_desktop.png"/>

## Features
#### 4 types of notes
- Normal notes with a rich text editor (text + image)
- Ordered (with statuses) notes (tasks)
- Drawings
- Swipe-to-Organize notes (a two-column view where you can swipe notes left or right to sort them into categories, like "In Process" and "Done." Each side has a distinct color that you can customize for easy visual recognition)

#### Sorting
- Folders — organize your notes with a custom folder structure

#### Sync
- Cloud sync of data (Google Drive)
- Local LAN sync — get data from another device on the same Wi-Fi network

#### Extras
- Settings screen — centralized place for preferences
- One note text widget (for Android)
- Light & Dark theme of interface
- Dynamic, automatically adjusting interface colors to match the device theme (for Android 12+)

## Tech Stack
- Android SDK
- Kotlin
- Kotlin Multiplatform (with Compose Multiplatform UI Framework)
- SQLite (through SQLDelight)
- DataStore
- Google Cloud with Google Drive API
- [Compose Rich Editor by Mohamed Rejeb](https://github.com/MohamedRejeb/compose-rich-editor)

## Other
- This is the Kotlin Multiplatform Project - one project for multiple OSes (Android & PC). Most of the UI and business logic are shared
- If you want to create your own executables, to enable sync, you need to create your own Google Cloud Project and create an OAuth credentials. For the Desktop version, download the credential, rename it to "auth.json" and move to "desktopApp/src/main/resources/"
- While creating that app, [Android App Architecture](https://developer.android.com/topic/architecture#recommended-app-arch) recommendations are used

## Support
If you find this app useful, you can send me tip [here](https://app.lava.top/lestec), or install my game and purchase in-game currency [there](https://play.google.com/store/apps/details?id=com.yurhel.alex.minesweeper).