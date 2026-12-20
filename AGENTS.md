# How to Show Snackbar in HarmonyOS Wearables

HarmonyOS smart watch codelab ("Feedback lab") that compares the native toast with an in-page snackbar. A home menu opens six screens on one page: native toast with `PromptAction.showToast` (custom message, duration slider, a timed three-message sequence), a custom snackbar with tone, duration, "until dismissed" mode and a Details action, a workout list with Delete and Undo, a simulated sync with Retry, a FIFO queue with a limit, and an event history. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page; screens switch on a `screen` state string, no router |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`PromptAction`), Basic Services Kit (`BusinessError`), Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_show_snackbar` |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home menu, the six demo screens, snackbar overlay, timers and cleanup on page hide |
| `entry/src/main/ets/services/SnackbarController.ets` | UI-independent queue and timing: 1 visible + 5 waiting, 200 ms tick, pause/resume, stale-click protection by id |
| `entry/src/main/ets/services/NativeToastService.ets` | Validates the message (non-empty, max 80 chars) and clamps duration to 1500–3000 ms before `showToast` |
| `entry/src/main/ets/components/SnackbarCard.ets` | Scrollable snackbar card: tone label, message, action, pause and dismiss buttons, waiting count |
| `entry/src/main/ets/model/FeedbackModels.ets` | `FeedbackTone`, `SnackbarAction`, `DismissReason`, `SnackbarRequest`, `SnackbarViewState`, demo workouts, tone colors |

## How the snackbar works

- `SnackbarController.enqueue` returns `-1` for an empty message or a full queue; callers change their data only when an id is returned (the Undo flow deletes the workout only after acceptance).
- Durations are clamped to 2–15 s; `0` means "until dismissed". The countdown starts when a snackbar becomes visible, not when it is queued.
- The UI subscribes through `CallbackSnackbarObserver` (a class, not an object literal, because of ArkTS rules) and gets fresh `SnackbarViewState` snapshots.
- While a snackbar is visible the covered content is disabled; only the card's buttons (and "Go online" on the Retry screen) respond.
- Leaving the page (`onPageHide`, `aboutToDisappear`) clears the queue, toast timers and the sync timer. The sync is simulated; there is no network call.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
