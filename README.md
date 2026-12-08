# Arrow Escape – Brain Puzzle (Unity / C#)

Original offline Android puzzle game. 500 solvable levels, 3 lives, hint / undo / restart,
daily challenge, coins, shop (5 arrow themes + 5 backgrounds), 10 achievements, AdMob.

## Quick start (5 minutes)
1. Unity Hub -> New project -> **2D (Built-in or URP)**, Unity 2022.3 LTS or Unity 6. Android Build Support installed.
2. Close Unity, copy this `Assets/` folder over the project's `Assets/`, reopen.
3. Menu **Arrow Escape -> 1. Setup Project** (creates scene, portrait, IL2CPP, ARM64+ARMv7, API 23+, set package id inside `Assets/Editor/BuildTools.cs`).
4. Menu **Arrow Escape -> 2. Validate All 500 Levels** (console must say 0 broken).
5. Press **Play** (Game view: 9:16 / 1080x1920). Everything is generated at runtime – no scene wiring, no art/audio files.

## AdMob
- Import Google Mobile Ads Unity plugin (github.com/googleads/googleads-mobile-unity).
- Assets -> Google Mobile Ads -> Settings: enter your Android **App ID**.
- Replace the test ad unit ids at the top of `Assets/Scripts/Ads.cs`.
- Setup step adds the `GOOGLE_MOBILE_ADS` define automatically. Without the plugin, ads are simulated.
- Banner always at bottom; interstitial only after every 4th completed level (and >= 90 s apart, never before level 3); rewarded = extra hint, +50 coins, continue after game over.

## Build
- Set keystore env vars (AE_KEYSTORE, AE_KEYSTORE_PASS, AE_KEY_ALIAS, AE_KEY_PASS) or Player Settings -> Publishing Settings.
- **Arrow Escape -> 3. Build APK** -> `Builds/ArrowEscape.apk` (side-load testing)
- **Arrow Escape -> 4. Build AAB** -> `Builds/ArrowEscape.aab` (upload to Google Play Console)
- Headless: `Unity -batchmode -quit -projectPath . -executeMethod ArrowEscape.EditorTools.BuildTools.BuildAab`

## Play Store checklist
Package id, app icon (Player Settings), privacy policy URL (required with ads), Data Safety form (AdMob),
content rating, target API level per Google's current requirement.

## How levels are generated (always solvable)
Arrows are placed one by one; a new arrow is only placed if its forward ray is empty of arrows
already on the board. Removing them in reverse placement order always works. Tiers scale board
size (4x4 -> 9x12) and fill (45% -> 88%). Level N always yields the same board (seeded).

## Build the APK in the cloud (no Unity on your PC)
1. Upload this whole project (with `.github/`, `Assets/`, `Packages/`, `ProjectSettings/`) to a new GitHub repo, branch `main`.
2. Add repo secrets UNITY_LICENSE, UNITY_EMAIL, UNITY_PASSWORD (see https://game.ci/docs/github/activation).
3. Actions tab -> "Build APK" -> Run workflow. When finished, download the `ArrowEscape-APK` artifact (zip) -> extract -> install `ArrowEscape.apk` on the phone.
