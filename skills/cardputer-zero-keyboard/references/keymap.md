# Cardputer Zero key map

This reference covers the onboard 46-key keyboard on the Linux-based M5Stack Cardputer Zero. The table is in physical order, left to right. The electrical matrix uses different row and column numbers. [Official keycap overlay](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/f7fb28573f98d09020c1a125f71bcf1956ef8d35/assets/docs/latest_key_sticker.png) · [Hardware specification](https://docs.m5stack.com/en/CardputerZero)

## Physical key map

The `KEY_*` values and symbol codes are Linux evdev values from the pinned Cardputer Zero v5 overlay. The `Shift` column shows expected text in a US layout. `Shift` updates modifier state and the text backend resolves case or shifted digits. The `SYM` column pairs each printed symbol with its evdev code number and assumes the Cardputer Zero symbol map is active. A dash means the layer uses the base event or has no separate printable result, except where marked **No key**.

| Row | Keycap | Base output and evdev code | `Shift` text (US) | `SYM` output and code | `Fn` action and code |
|---|---|---|---|---|---|
| Flanking display | Esc / Home | Escape, `KEY_ESC` | — | — | — |
| Flanking display | Tab / Talk | Tab, `KEY_TAB` | — | — | — |
| Digits | `1` | `1`, `KEY_1` | `!` | `!` (26) | F1, `KEY_F1` |
| Digits | `2` | `2`, `KEY_2` | `@` | `@` (27) | F2, `KEY_F2` |
| Digits | `3` | `3`, `KEY_3` | `#` | `#` (39) | F3, `KEY_F3` |
| Digits | `4` | `4`, `KEY_4` | `$` | `$` (40) | F4, `KEY_F4` |
| Digits | `5` | `5`, `KEY_5` | `%` | `%` (41) | F5, `KEY_F5` |
| Digits | `6` | `6`, `KEY_6` | `^` | `^` (43) | F6, `KEY_F6` |
| Digits | `7` | `7`, `KEY_7` | `&` | `&` (51) | F7, `KEY_F7` |
| Digits | `8` | `8`, `KEY_8` | `*` | `*` (52) | F8, `KEY_F8` |
| Digits | `9` | `9`, `KEY_9` | `(` | `(` (53) | F9, `KEY_F9` |
| Digits | `0` | `0`, `KEY_0` | `)` | `)` (94) | F10, `KEY_F10` |
| Digits | Backspace | Delete left, `KEY_BACKSPACE` | — | — | Delete right, `KEY_DELETE` |
| Q row | SYM | Symbol layer, `KEY_CD` | — | — | — |
| Q row | `Q` | `q`, `KEY_Q` | `Q` | `~` (55) | Play/pause, `KEY_PLAYPAUSE` |
| Q row | `W` | `w`, `KEY_W` | `W` | `` ` `` (69) | Previous track, `KEY_PREVIOUSSONG` |
| Q row | `E` | `e`, `KEY_E` | `E` | `_` (70) | Next track, `KEY_NEXTSONG` |
| Q row | `R` | `r`, `KEY_R` | `R` | `-` (71) | — |
| Q row | `T` | `t`, `KEY_T` | `T` | `+` (72) | — |
| Q row | `Y` | `y`, `KEY_Y` | `Y` | `=` (73) | — |
| Q row | `U` | `u`, `KEY_U` | `U` | `[` (74) | Brightness down, `KEY_BRIGHTNESSDOWN` |
| Q row | `I` | `i`, `KEY_I` | `I` | `]` (75) | Brightness up, `KEY_BRIGHTNESSUP` |
| Q row | `O` | `o`, `KEY_O` | `O` | `{` (76) | F11, `KEY_F11` |
| Q row | `P` | `p`, `KEY_P` | `P` | `}` (77) | F12, `KEY_F12` |
| A row | Shift | Left Shift, `KEY_LEFTSHIFT` | — | — | — |
| A row | `A` | `a`, `KEY_A` | `A` | `;` (79) | Mute, `KEY_MUTE` |
| A row | `S` | `s`, `KEY_S` | `S` | `:` (80) | Volume down, `KEY_VOLUMEDOWN` |
| A row | `D` | `d`, `KEY_D` | `D` | `'` (81) | Volume up, `KEY_VOLUMEUP` |
| A row | `F` | `f`, `KEY_F` | `F` | **No key** | Up, `KEY_UP` |
| A row | `G` | `g`, `KEY_G` | `G` | `"` (82) | — |
| A row | `H` | `h`, `KEY_H` | `H` | `<` (83) | Help, `KEY_HELP` |
| A row | `J` | `j`, `KEY_J` | `J` | `>` (85) | Screenshot / PrintScreen, `KEY_SYSRQ` |
| A row | `K` | `k`, `KEY_K` | `K` | `\` (86) | Home, `KEY_HOME` |
| A row | `L` | `l`, `KEY_L` | `L` | `\|` (89) | Page Up, `KEY_PAGEUP` |
| A row | OK | Enter, `KEY_ENTER` | — | — | — |
| Z row | Fn | Function layer, `KEY_DVD` | — | — | — |
| Z row | Ctrl | Left Control, `KEY_LEFTCTRL` | — | — | — |
| Z row | Alt | Left Alt, `KEY_LEFTALT` | — | — | — |
| Z row | `Z` | `z`, `KEY_Z` | `Z` | **No key** | Left, `KEY_LEFT` |
| Z row | `X` | `x`, `KEY_X` | `X` | **No key** | Down, `KEY_DOWN` |
| Z row | `C` | `c`, `KEY_C` | `C` | **No key** | Right, `KEY_RIGHT` |
| Z row | `V` | `v`, `KEY_V` | `V` | `,` (90) | — |
| Z row | `B` | `b`, `KEY_B` | `B` | `.` (91) | Insert, `KEY_INSERT` |
| Z row | `N` | `n`, `KEY_N` | `N` | `/` (92) | End, `KEY_END` |
| Z row | `M` | `m`, `KEY_M` | `M` | `?` (93) | Page Down, `KEY_PAGEDOWN` |
| Z row | Space | Space, `KEY_SPACE` | Space | — | — |

`SYM+F/Z/X/C` map to `KEY_RESERVED` in this overlay. Keys promoted to a symbol can have surprising raw names. For example, `SYM+1` produces evdev code 26, named `KEY_LEFTBRACE`, and the Zero symbol map translates it to `!`. `Shift+1` uses the ordinary `KEY_1` path and can also type `!` in the US layout. The Launcher applies a device keymap for these codes, so use the backend's decoded text and verify onboard and external keyboards separately if your app accepts both. [V5 device-tree keymaps](https://github.com/m5stack/m5stack-linux-dtoverlays/blob/a3fd3e83c0247e16e194e7e40f7fc1f5be933dd4/modules/CardputerZero/cardputerzero-v5-overlay.dts) · [Console symbol map](https://github.com/m5stack/m5stack-linux-dtoverlays/blob/a3fd3e83c0247e16e194e7e40f7fc1f5be933dd4/modules/tca8418-1.0/tca8418_keypad_m5stack_keymap.map) · [Launcher translation](https://github.com/CardputerZero/launcher/blob/d59f15918c473bc61de13b4960d69ce0e7514899/ext_components/cp0_lvgl/src/cp0/cp0_keyboard_keymap.c)

## Modifiers

| Modifier | What the app should expect |
|---|---|
| `SYM` | Blue legends. Use resolved punctuation or the installed Zero symbol map for a raw input backend. |
| `Shift` | Shifted text and shortcuts. Letter case follows the text backend, and shifted digits follow its layout. |
| `Fn` | Orange legends. The driver emits resolved Linux codes for assigned functions. |
| `Ctrl` | Held Control modifier. Route supported chords through the app's shortcut handling. |
| `Alt` | Held Alt modifier. Check toolkit or shell handling for chords that may be reserved. |

`SYM`, `Shift`, and `Fn` each have a hold mode (steady LED), a one-shot mode (slow blink after a tap), and a locked mode (fast blink after a double tap). Release a held modifier to end hold mode. One-shot clears after the ordinary chord is released, or the modifier can be tapped again to cancel. Tap a locked modifier to unlock it. Let the driver own those transitions and the LEDs. [Official modifier behavior](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/f7fb28573f98d09020c1a125f71bcf1956ef8d35/docs/en/CP0_keys.md) · [Driver state machine](https://github.com/m5stack/m5stack-linux-dtoverlays/blob/a3fd3e83c0247e16e194e7e40f7fc1f5be933dd4/modules/tca8418-1.0/tca8418_fsm.c)

The pinned driver allows `Shift` with `Fn`, and it prevents `SYM` from activating alongside either layer. Ordinary keys keep the event code selected at press time until their release. For example, the stock Python app documents `Shift+Fn+L/M` for scrolling. `Ctrl` and `Alt` continue to use held modifier semantics. Confirm any extra combinations in the target stack and avoid implementing a second layer state machine in the app. [Driver layer handling](https://github.com/m5stack/m5stack-linux-dtoverlays/blob/a3fd3e83c0247e16e194e7e40f7fc1f5be933dd4/modules/tca8418-1.0/tca8418_keypad_m5stack.c) · [Usage guide](https://docs.m5stack.com/en/compute/cardputerzero/usage#python)

## Native controls

- `Fn+S/D` lowers/raises volume, `Fn+A` mutes, and `Fn+U/I` lowers/raises screen brightness. `Fn+Q/W/E` handles play/pause, previous track, and next track when supported. `Fn+H` requests help and `Fn+J` requests a screenshot. The effect depends on the active runtime and the component handling the event. See [native shortcut routing](integration.md#native-shortcuts).
- Short `Esc` is Escape. The stock launcher uses long `Esc` to return Home. Short `Tab` is Tab. The stock Home screen uses long `Tab` for screen lock. The `Talk` legend describes a separate voice feature whose availability depends on the image. [Stock usage guide](https://docs.m5stack.com/en/compute/cardputerzero/usage) · [Official key specification](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/f7fb28573f98d09020c1a125f71bcf1956ef8d35/docs/en/CP0_keys.md)
- The side Boot button selects USB boot at power-on. The USB switch changes the USB connection path and the power switch controls device power. Treat them as hardware controls outside the app keyboard map. [Hardware specification](https://docs.m5stack.com/en/CardputerZero)

The overlay, symbol table, and Launcher source were cross-checked at the linked revisions. Physical-device checks are listed in [the integration guide](integration.md#verification-checklist).
