# Opening Trainer

A chess opening trainer for Android. Enter your white and black lines, then drill them: you play one side, the opponent answers at random from your prepared branches. Includes Stockfish analysis with an evaluation bar. Works offline.

## Get the APK (no Android Studio needed)

1. Create a new empty repository on github.com (click **+** > **New repository**, name it `chess-opening-trainer`, leave "Add a README" unticked).
2. On the new repository page click **uploading an existing file**.
3. Unzip this project and drag **everything inside the folder** into the browser (include `debug.keystore`). Include the hidden `.github` folder (it holds the build recipe). If your file manager hides it, turn on "show hidden files".
4. Click **Commit changes**.
5. Open the **Actions** tab. A run called "Build Android APK" starts by itself and takes about 5 minutes.
6. When it shows a green tick, open the run and download **opening-trainer-apk** at the bottom. Unzip it to get `app-debug.apk`.
7. Copy the APK to your phone and open it. Android asks you to allow installs from this source the first time.

To rebuild later, open Actions > Build Android APK > **Run workflow**.

## Updating the app later

1. In your repository open `www/index.html`, click the pencil icon, paste the new version, Commit changes. (Or Add file > Upload files and upload the new `www/index.html` over the old one.)
2. The build runs again by itself. Download the new APK from Actions.
3. Open it on your phone and tap Update. Your saved lines stay, because every build uses the same `debug.keystore`.

Keep `debug.keystore` in the repository. If you ever install a build made without it, uninstall first and restore from Backup.

## App icon

The icon (dark knight in front, white queen and bishop behind, black background) lives in `icons/`. The build copies it into the Android app automatically. The upload needs the whole `icons` folder.

## If some files will not upload

Folders that start with a dot (`.github`) are hidden on Mac and sometimes skipped when you drag and drop. Without `.github/workflows/android.yml` GitHub has no build recipe, so no APK appears.

Fix: in your repository click **Add file > Create new file**. In the name box type `.github/workflows/android.yml` (typing each `/` makes a folder). Paste the contents of `workflow-android.yml.txt` from this project, then click **Commit changes**.

The `.gitignore` file is optional and can be skipped.

## What is inside

- `www/` the app itself (plain HTML, chess.js and Stockfish 10 bundled locally)
- `capacitor.config.json`, `package.json` wrap `www/` as an Android app with Capacitor
- `.github/workflows/android.yml` builds the APK on GitHub's servers

Your repertoire is stored on the phone. Use Repertoire > Backup to copy it somewhere safe.

## Note

The APK is a debug build, fine for personal use. Publishing on the Play Store needs a signed release build.
