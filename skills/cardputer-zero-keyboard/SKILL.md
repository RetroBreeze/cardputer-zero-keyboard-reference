---
name: cardputer-zero-keyboard
description: Implement, port, review, or debug keyboard input for M5Stack Cardputer Zero (CardputerZero or CP0) apps and games. Use for key bindings, menus, game controls, text fields, SYM or Fn, and preserving native volume and brightness shortcuts.
---

# Cardputer Zero keyboard

1. Confirm the board and input backend from the project's build files, dependencies, and input entry point. Cardputer Zero uses Linux. `M5Cardputer.h`, `M5Cardputer.update()`, and `keysState()` identify the Arduino Cardputer/ADV path. When porting, use the Zero project's input backend.
2. Find whether the affected screen is navigation, text entry, or gameplay. Check the target's installed headers or pinned source before choosing APIs. Use these search terms to locate the relevant code.

   | Search for | Inspect |
   |---|---|
   | `LV_EVENT_KEYBOARD`, `cp0_keyboard_` | Launcher CP0 events, input contexts, and filters |
   | `LV_EVENT_KEY`, `APP_KEY_INPUT_DEVICE` | LVGL focus handling and Template input routing |
   | `EV_KEY`, `libevdev`, `SDL_TEXTINPUT` | Raw Linux events or framework text delivery |

3. Apply the rules for the active input context.

   - **Menus and games.** Map bare `F` up, `X` down, `Z` left, and `C` right. Accept resolved arrows as aliases where supported. Dispatch once per event. Use press and release for continuous movement and clear held actions on focus loss, pause, or input-context changes.
   - **Text entry.** Let bare `F/X/Z/C` type, and use resolved `Fn` arrows for caret movement. Insert the backend's translated text so `SYM` and `Shift` work in held, one-shot, and locked modes. Route `Ctrl`, `Alt`, and editing keys through the app's shortcut or editing path.
   - **Native actions.** Identify which component handles shortcuts while the app is active. Keep `Fn+S/D` volume, `Fn+U/I` brightness, `Fn+A` mute, and other applicable platform actions working. Yield platform-owned events through app filters. Standalone apps that own a shortcut should route it once through their existing platform integration. Recognize delivered function codes even if the backend omits its `Fn` flag.

4. Open the relevant section if you need implementation details.

   - [Menus](references/integration.md#menu-navigation), [text entry](references/integration.md#text-entry), or [gameplay and gamepad presets](references/integration.md#gameplay).
   - [Identify the backend](references/integration.md#identify-the-backend) or [trace a key](references/integration.md#trace-a-key).
   - [Every key and layer](references/keymap.md#physical-key-map) or [modifier behavior](references/keymap.md#modifiers).

5. Verify one real input sequence through the changed path. Check that bare movement keys type when text is focused, a `SYM` symbol appears once per press, held movement ends on release, and native shortcuts still work in the affected launch mode, as applicable. Report which checks were run on hardware.
