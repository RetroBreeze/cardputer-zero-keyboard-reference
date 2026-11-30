# Integrating Cardputer Zero input

Use the app's existing input path and pick the recipe for the screen that owns focus. Use the [key map](keymap.md) when looking up a symbol, modifier, or native shortcut.

## Identify the backend

| Project signals | Input path |
|---|---|
| `LV_EVENT_KEYBOARD`, `keyboard_input.h`, `cp0_keyboard_` | Launcher CP0 LVGL backend. Check the checked-out header and input context. |
| `APP_KEY_INPUT_DEVICE`, `src/platform/linux_input.cpp`, `navbar` | Official Template. Its Linux reader currently maps a small set of navigation and soft keys. Extend the project's input path for additional movement or text, using a text-capable backend when needed. |
| `EV_KEY`, `libevdev`, a toolkit text event, or an SDL backend | Standalone Linux app. Use key events for physical bindings and the toolkit or platform's translated text for typing. |
| `M5Cardputer.h`, `M5Cardputer.Keyboard`, `keysState()` | Arduino Cardputer/ADV code. During a port, implement the Zero bindings in the Linux application's input path. |

The Template and Launcher ship different input implementations. On the pinned Launcher CP0 backend, `LV_EVENT_KEY` with `lv_event_get_key()` serves ordinary LVGL focus navigation. `LV_EVENT_KEYBOARD` delivers a borrowed `const struct key_item *` to the active screen through the event parameter before the native keypad path. Copy fields you need after the callback. Use one path per action so the same input cannot activate both handlers. [Template Linux input](https://github.com/CardputerZero/Template/blob/477fa6d217b683e3084c361a757f03dc8ca9f753/src/platform/linux_input.cpp) · [Launcher input contract](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/docs/current-implementation-and-components.md#input-delivery-contract)

| CP0 field | Use |
|---|---|
| `key_code` | Linux code at backend entry, already mapped by the driver when it applies `SYM` or `Fn`. Use it to identify the input and pair press and release. |
| `semantic_key` | Context-aware action code. The pinned Launcher aliases `F/X/Z/C` to arrows in navigation and gameplay. The text context preserves the base code. |
| `utf8`, `codepoint`, `keysym` | Translated text and symbol information. `utf8` may contain terminal control sequences, so use the editing path for control keys and accept printable text through one insertion path. |
| `key_state`, `mods`, `input_context` | Distinguish press, release, and repeat. Use the supported modifier flags and context for shortcuts. Prefer resolved action codes for native functions. |

If your CP0 revision exposes `cp0_keyboard_set_input_context()`, set the context when entering a screen or focused editor and restore it when leaving. The pinned header exposes `KBD_INPUT_CONTEXT_NAVIGATION`, `KBD_INPUT_CONTEXT_TEXT`, and `KBD_INPUT_CONTEXT_GAME`. Check the raw code and modifier state before using a semantic alias for an unmodified app binding. This matters when a shortcut shares a movement letter. [Keyboard header](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/include/keyboard_input.h) · [Navigation mapping](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/include/cp0_keyboard_navigation_contract.h)

## Menu navigation

Bind bare `F` up, `X` down, `Z` left, and `C` right on screens where letters are available for navigation. Recognize actual arrow events where supported, including `Fn` arrows and external keyboards. If the runtime already aliases the letters, use its result through a single handler. Use short `Esc` for back and `Enter` / `OK` for confirm where appropriate. For screen-specific actions, the physical `4`–`8` keys line up below the display and can have corresponding on-screen labels. [M5Stack key design guidance](https://cardputer.cc/#/documents/cp0-keys)

| Input | Expected outcome |
|---|---|
| Tap bare `F`, `X`, `Z`, `C` | One move in the corresponding direction per tap. |
| Tap `Fn+F` or an external Up arrow | The same Up action once, when arrow aliases are enabled. |
| Open a focused editor and press `F` | Insert `f` and leave menu selection alone. |

## Text entry

When an editor owns focus, accept the backend's translated text. Preserve `SYM` punctuation, `Shift` capitalization, and the backend's composition handling. Use resolved arrows for the caret and dedicated actions for `Tab`, `Enter`, `Esc`, Backspace, and forward Delete. Match supported `Ctrl` and `Alt` chords before text insertion. Route a handled shortcut once and keep its base letter out of the field. On focus exit, return to the screen's navigation or game context.

With the pinned CP0 hardware backend, insert printable `utf8` on physical press, with repeat where intended. The release event can also carry UTF-8, and inserting it duplicates text. Preserve the app's text-commit path where used. For example, the pinned `cp0_keyboard_inject_text()` marks its `RPC_TEXT` commits as released and sets `key_code` to zero. For raw evdev, apply the [Zero symbol map](keymap.md#physical-key-map) to the onboard keyboard and use the configured layout for external keyboards. The same Linux code can mean different text on those devices. [Launcher translation code](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/src/cp0/cp0_lvgl_keyboard.c)

When a custom editor handles `LV_EVENT_KEYBOARD` and would also receive keypad actions, use the project's scoped keypad routing. The pinned dispatcher can forward numeric Linux codes to the LVGL keypad when an explicit conversion is missing. Their values can collide with LVGL key constants. Where available, set `cp0_keyboard_set_lvgl_keypad_intercept()` on focus to suppress keypad delivery while retaining the custom event and global shortcut handler. Restore the previous setting when the editor releases focus. [Launcher dispatcher](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/src/cp0/cp0_keyboard_lvgl_input.c)

| Input | Expected outcome |
|---|---|
| Tap `F/X/Z/C` while editing | Insert `fxzc`. |
| Tap `SYM`, wait for one-shot, then press `A` twice | Insert `;a`. In locked mode, the same two `A` presses give `;;`. |
| Press `Shift+F`, then `Fn+Z` | Insert `F`, then move the caret left once. |
| Press `Fn+Backspace` | Delete forward once. Plain Backspace deletes backward. |
| Invoke an assigned `Ctrl` or `Alt` chord | Perform the shortcut once and insert no base letter. |

## Gameplay

The built-in Tank game uses bare `F/X/Z/C` to steer and `Space` to fire. `Space` can restart after a win or loss. The recommended default follows that pattern. The extra buttons are available as the game needs them. Show physical key names in the controls screen. [M5Stack Tank controls](https://docs.m5stack.com/en/compute/cardputerzero/usage#tank) · [Tank game handler](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/projects/APPLaunch/main/ui/page_app/ui_app_tank_battle.cpp)

| Gamepad role | Physical key | Suggested use |
|---|---|---|
| D-pad | `F` ↑, `X` ↓, `Z` ←, `C` → | Move or navigate |
| A | `Space` | Primary action, such as fire or jump |
| B | `J` | Secondary action, such as dodge |
| X | `K` | Interact or reload |
| Y | `L` | Special ability or swap item |
| Start / Confirm | `Enter` / `OK` | Start or confirm |
| Pause / Back | Short `Esc` | Pause or go back while preserving long `Esc` where supported |

Offer **WASD** as an alternate preset where the app supports presets or remapping. Use `W` ↑, `S` ↓, `A` ←, `D` →. Show the active preset in the controls screen. Match bare letter bindings using `key_code` so the backend's `semantic_key` aliases do not re-enable `F/X/Z/C` in WASD mode. Accept actual arrow codes where the project supports them. The resolved `Fn+W/A/S/D` events are previous track, mute, volume down, and volume up. They belong to the active native shortcut path. [Official key guide](https://cardputer.cc/#/documents/cp0-keys)

For continuous movement, add the pressed input to held state, remove that input on its release even if the modifier state changed, and read held state in the game update. Track the source inputs separately if a physical key and an arrow alias can both be held. Use an initial press for one-shot actions and enable repeat only for actions that need it. Reset held inputs on focus loss, context change, pause, preset change, or device disconnect. Require a fresh press to re-enter held state after a reset. Verify the actual key chords on a Zero before relying on simultaneous directions and actions.

| Input | Expected outcome |
|---|---|
| Hold `C`, tap `Space`, release `Space`, then release `C` | Move right, fire once for a one-shot weapon, keep moving through `Space` release, then stop. |
| Hold two compatible directions and fire in a game with diagonals | Movement and fire work together if the device reports the chord. |
| With WASD active, tap `W/S/A/D` and then try `Fn+W/A/S/D` | The four bare keys move in their assigned directions. The `Fn` chords trigger the supported native actions without game movement. |
| Hold a direction and tap each assigned `J`, `K`, or `L` | The matching action fires and movement stays held. |
| Pause or lose focus while a direction is held | Clear movement before returning to gameplay. |

## Native shortcuts

Verify ownership in the actual launch mode. The Launcher's global hint handler processes resolved volume, mute, brightness, and screenshot events. The pinned policy also recognizes `Ctrl+Alt+S` for screenshots and Shift with resolved `F10` for a display reset. Media transport and contextual Help depend on the active app or service. An external app may run alongside a global handler or in a setup where it must pass the action to its own system integration. Verify by observing the effect with the app focused. Treat volume and brightness as repeatable only when the active owner supports it, and mute as a single toggle per press. [Launcher global shortcut policy](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/projects/APPLaunch/main/ui/model/global_hint_policy.cpp)

The CP0 key filter runs before custom events, the global handler, and native keypad delivery. A filter that consumes all gameplay or text events can swallow these shortcuts. Leave platform-owned actions available to that handler. A Linux exclusive grab can likewise prevent another process from receiving a key. Prefer the app's existing input ownership and bind shortcuts to the delivered function codes. On the pinned v5 driver, the Fn button itself reports `KEY_DVD`, whereas the pinned Launcher sets its `KBD_MOD_FN` bit from `KEY_FN`. Treat that bit as backend-dependent when resolving native actions. [Launcher dispatcher](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/src/cp0/cp0_keyboard_lvgl_input.c) · [Launcher event translation](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/src/cp0/cp0_lvgl_keyboard.c) · [V5 device-tree keymaps](https://github.com/m5stack/m5stack-linux-dtoverlays/blob/a3fd3e83c0247e16e194e7e40f7fc1f5be933dd4/modules/CardputerZero/cardputerzero-v5-overlay.dts)

Where the runtime owns long `Esc`, handle Pause or Back through its short-press action. If the project delivers raw `Esc` edges, wait until release and act only if the runtime did not handle a long press. Dispatching Pause or Back on the shared initial down would also affect long `Esc`. [M5Stack keyboard operations](https://docs.m5stack.com/en/compute/cardputerzero/usage#2-keyboard-operation)

## Trace a key

On the Zero, identify the onboard `tca8418c` device via `/proc/bus/input/devices`, the udev alias `/dev/input/cardputer-zero-internal` when present, or the project's configured device. The Launcher recognizes `LV_LINUX_KEYBOARD_DEVICE`. The Template uses the `APP_KEY_INPUT_DEVICE` build setting when configured. With `evtest` available, point it at the identified device and leave it shared. [Keyboard udev rule](https://github.com/m5stack/m5stack-linux-dtoverlays/blob/a3fd3e83c0247e16e194e7e40f7fc1f5be933dd4/modules/tca8418-1.0/99-cardputer-zero-keyboard.rules) · [Launcher device setup](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/src/cp0/cp0_lvgl_keyboard.c)

```sh
cat /proc/bus/input/devices
evtest /dev/input/cardputer-zero-internal
```

Use the identified event path in the second command if the alias is absent. Raw `EV_KEY` values are `1` for press, `0` for release, and `2` for repeat when emitted. The backend may generate its own repeat. Compare the raw code with the app's resolved action or text and the current focus. On a stock image that includes [FactoryTest](https://github.com/CardputerZero/FactoryTest), its Input Test page can also show base, `Fn`, and `SYM` events. Use a log in the target app to verify the full path to text insertion, movement, or a native action.

| Symptom | First check |
|---|---|
| Bare `F` moves a caret or menu instead of typing | Verify who owns focus and which input context the backend is using. |
| `SYM+A` types the wrong character or drops it | Trace code 79 and check that the app uses Zero symbol translation. |
| One tap moves twice | Check whether both the native and custom event paths dispatch the same action. |
| Held movement survives a release or pause | Trace the recorded input code and the release or focus transition. |
| Volume or brightness fails in the game but works on Home | Verify the launch mode, native shortcut owner, global filter, and device grab. |

## Verification checklist

Record the board, OS image, backend revision, launch mode, and whether results came from a desktop simulator or physical Zero. A simulator can verify routing and focus. Hardware confirms the keycodes, sticky layers, LEDs, simultaneous presses, and visible native effects.

- [ ] Walk all 46 rows of the [physical key map](keymap.md#physical-key-map). Confirm base press and release, shifted text, and each assigned `SYM` and `Fn` result. Check short `Esc`/`Tab`, `Enter`/`OK`, `Space`, and both Delete directions.
- [ ] Check held, one-shot, and locked `SYM`, `Shift`, and `Fn`, including reset or unlock and the associated LEDs. Exercise a `Ctrl` chord, an `Alt` chord, and a `Ctrl+Shift` chord where assigned. Check that releases clear the modifier and verify any additional combinations used by the app.
- [ ] Walk the menu, editor, and gameplay input sequences above. Try the native volume and brightness keys during gameplay, pause, and any text modal. Check mute, media, Help, screenshot, and long `Esc` where the target image and app support them.
