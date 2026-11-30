# Cardputer Zero Keyboard Reference

A developer reference and installable Agent Skill for keyboard input on the Linux-based M5Stack Cardputer Zero.

- [Keyboard map](skills/cardputer-zero-keyboard/references/keymap.md) covers all 46 keys, `SYM`, `Shift`, `Fn`, `Ctrl`, `Alt`, Linux event codes, and native shortcuts.
- [Integration guide](skills/cardputer-zero-keyboard/references/integration.md) covers menus, text fields, games, and input diagnostics. The [gamepad presets](skills/cardputer-zero-keyboard/references/integration.md#gameplay) include the built-in Tank layout and optional WASD.
- [Cardputer ADV reference and Arduino examples](cardputer-keyboard-reference/README.md) cover the older ESP32-based model. [Original ADV repository](https://github.com/RetroBreeze/cardputer-keyboard-reference/tree/9aaeb1eb6c42fc1556eeccbe070ded9a4989e08c)

For Zero menus and games, use bare `F` ↑, `X` ↓, `Z` ←, and `C` →. With a text field focused, those keys type normally and `Fn` arrows move the caret. Use the input backend's translated text to preserve `SYM` punctuation. Keep native shortcuts such as `Fn+S/D` for volume and `Fn+U/I` for brightness working while the app has focus. [M5Stack key guide](https://cardputer.cc/#/documents/cp0-keys)

## Install the agent skill

Copy the entire [`skills/cardputer-zero-keyboard`](skills/cardputer-zero-keyboard/SKILL.md) folder to a skill directory your agent reads. For a project that discovers skills under `.agents/skills/`, run this from the consuming project and substitute the path to your checkout.

```sh
mkdir -p .agents/skills
cp -R /path/to/cardputer-zero-keyboard-reference/skills/cardputer-zero-keyboard .agents/skills/
```

Try asking your agent to “Use the `cardputer-zero-keyboard` skill to review this app's input handling and fix any lost navigation, symbol entry, or native shortcuts.” The installed folder contains the key map and integration recipes. [Agent Skills specification](https://agentskills.io/specification)

## Upstream references

- [M5Stack Cardputer Zero hardware documentation](https://docs.m5stack.com/en/CardputerZero)
- [Cardputer Zero usage guide](https://docs.m5stack.com/en/compute/cardputerzero/usage)
- [Official application Template](https://github.com/CardputerZero/Template)
- [Launcher input delivery contract](https://github.com/CardputerZero/launcher/blob/master/docs/current-implementation-and-components.md#input-delivery-contract)
