# Sportwatch How To Pin QR

SportWatch codelab that turns a 4-digit PIN into a QR code with the built-in `qrcode` component. One page with a numeric keypad, Del and Reset buttons; the QR code appears when the fourth digit is entered. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12) compatible, no target set (`build-profile.json5`) |
| System modules | None; only the built-in `qrcode` component |
| Permissions | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | PIN state, digit handlers, `updateDisplay()` |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | PIN text, QR code, keypad |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Fixed 454x454 px page and element sizes |
| `entry/src/main/js/MainAbility/app.js` | App lifecycle; its QR data and handlers are leftovers that the page does not use |

## How the QR code works

- The code contains the text `PIN:` followed by the digits, not the digits alone. A scanner must expect that prefix.
- The component is always present; its opacity is 0 until `codeRaw` has 4 characters.
- `codeRaw` is the value and `codeDisplay` the text on screen. Call `updateDisplay()` after every change to `codeRaw`.
- Each key has its own handler (`press0` to `press9`) that calls `appendDigit`; a fifth digit is ignored.
- The PIN is shown in clear text on screen and in the QR code. Do not use it for real secrets.
- `qrCol`, `qrBcol` and `qrSize` in `index.js` are not bound; size and colors come from the CSS.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. No sensors or services needed: Previewer, emulator or SportWatch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: `@system.*` modules and HML components, no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
