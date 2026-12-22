# Word Game Wearable

Smart wearable (HarmonyOS watch) word puzzle: swipe through letters on a ring to spell words that fill a crossword grid. 10 levels in four tiers (easy, medium, hard, expert), main words to complete a level and optional bonus words, three hints per level, letter shuffle, a first-run tutorial, a win page with a 1 to 5 star rating, statistics (play time, words found, fastest level) and settings for sound, haptics and theme. Sound effects play through `SoundPool`, feedback through the vibrator. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; route names in `PageNames` |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Media Kit (`media.createSoundPool`), Audio Kit, Sensor Service Kit (`vibrator`), Crypto Architecture Kit (secure random for shuffles), ArkUI (`window`, `PersistentStorage`) |
| Permissions | `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch GT 6 |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | `PersistentStorage` setup, `NavPathStack` provider, route map for `GamePage`, `WinPage`, `SettingsPage`, `StatisticsPage` |
| `pages/HomePage.ets` | Main menu |
| `pages/GamePage.ets` | Letter ring, swipe line, crossword grid, hint and shuffle buttons |
| `pages/WinPage.ets`, `StatisticsPage.ets`, `SettingsPage.ets` | Result with stars, stats, toggles |
| `viewmodel/GameViewModel.ets` | `GameState`: level state, word checks, hints, scoring |
| `utils/GamePage*.ets` | Gameplay split by concern: drawing, crossword styles, word, hint and state actions; `GamePageHost` is the interface `GamePage` implements |
| `model/LevelData.ets` | `LEVELS` (10 levels: letters, grid, words, bonus words, hint reveals), storage keys |
| `model/GamePageModels.ets` | Line points, crossword rows |
| `common/SoundManager.ets`, `HapticManager.ets`, `Constants.ets` | Sound pool singleton (initialized and released in `EntryAbility`), vibration, colors, sizes, page and settings keys |
| `components/` | Buttons and `StatsStore` (persisted stats) |
| `../resources/rawfile/*.mp3` | `correct_word`, `wrong_word`, `level_complete`, `shuffle`, `letter_select` |

## How the game works

- Score per level (`GameViewModel`): main `60 × found / total`, bonus `40 × found / total` (40 when a level has no bonus words), minus 20 per hint used, floored at 0.
- Persisted keys: `maxUnlockedLevel`, `currentLevelId`, sound, haptic and theme settings, tutorial flag (`Index.ets`) and stats (`StatsStore`).
- A new level needs a grid that matches its `words`, and every word must be spellable from `letters`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable). `entry/src/test/` and `entry/src/ohosTest/` hold only template Hypium tests.

## Conventions

- `HomePage.ets` imports the lite module `@system.app` but does not use it; prefer Stage model APIs in new code.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
