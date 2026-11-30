# Cardputer Zero Keyboard Implementation Plan

**Goal**

Give application developers a comprehensive Cardputer Zero keyboard reference and a portable Agent Skills package they can copy into a project.

**Scope**

Use the stock CardputerZero Linux image as the baseline. Cover the official Template and Launcher input paths first, with standalone Linux framework and evdev guidance for projects that use a different backend. Preserve the supplied Cardputer ADV reference and sketches as historical Arduino/C++ material. Keep the full Zero reference inside the copyable skill folder so the repository and installed skill share one set of tables and recipes.

## 1. Verify the keymap and input contracts

Create `skills/cardputer-zero-keyboard/references/keymap.md` as the canonical keyboard reference. Record upstream revisions and identify the OS image used for any hardware observations.

- [x] List all 46 physical keyboard keys in row order, one entry per key. For each, record its legend, base character or action, and known `Shift`, blue `SYM`, and orange `Fn` outputs. Mark unassigned and unverified combinations explicitly. Cross-check the overlay, official key guide, installed keymap and driver or Launcher source. Distinguish the legend, the Linux input event where observable, and the translated text or action. [Key specifications](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/main/docs/en/CP0_keys.md) · [Hardware reference](https://docs.m5stack.com/en/CardputerZero) · [Launcher symbol translation](https://github.com/CardputerZero/launcher/blob/master/ext_components/cp0_lvgl/src/cp0/cp0_keyboard_keymap.c)
- [x] Document each of the five modifiers. Cover hold, one-shot, lock, and unlock for `SYM`, `Shift`, and `Fn`, including how their LED states indicate the active mode. Cover ordinary held `Ctrl` and `Alt`, shortcut chords, and verified interactions between modifiers. Include `Esc`, `Tab`, `Enter` / `OK`, `Space`, and `Backspace`, and record any context-specific long-press actions against the image tested. Note the side Boot button, USB switch, and power switch in the hardware overview. [Key specifications](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/main/docs/en/CP0_keys.md) · [Stock usage guide](https://docs.m5stack.com/en/compute/cardputerzero/usage)
- [x] Record the physical directions `F` up, `X` down, `Z` left, and `C` right. List `Fn+S` / `Fn+D` for volume down/up, `Fn+U` / `Fn+I` for brightness down/up, and `Fn+A` for mute. Record media, help, screenshot, and Esc behaviors with their availability or owner where confirmed. [Key specifications](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/main/docs/en/CP0_keys.md) · [Stock usage guide](https://docs.m5stack.com/en/compute/cardputerzero/usage#2-keyboard-operation)
- [x] Review every published mapping against its source. Label differences across OS images or backends, and label hardware-only observations as pending until measured on a Zero.

## 2. Write the integration reference

Create `skills/cardputer-zero-keyboard/references/integration.md` with short recipes for a menu, a game, and a text input screen. Start each recipe from the target project's existing input path.

- [x] In menus and gameplay, bind bare `F/X/Z/C` as the default directional controls. Accept resolved arrows as aliases where the project supports them, and dispatch each event once. For game movement, track press and release, decide repeat policy per action, and clear held state when focus or input mode changes. Document the vendor's `4`–`8` soft-key convention when these numbers are available as app actions. [Key specifications](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/main/docs/en/CP0_keys.md) · [Official Template](https://github.com/CardputerZero/Template)
- [x] During text entry, let bare `F/X/Z/C` type normally. Use the backend's translated text events or UTF-8, preserve shifted text and `SYM` punctuation, and keep resolved `Fn` arrows available for caret movement where supported. Include examples of handling `Ctrl` and `Alt` shortcuts without also inserting the shortcut's base letter. Cover Tab, Enter, Esc, Backspace, forward Delete, and the return to navigation when editing ends. Document how to diagnose a raw input path that has key events but lacks translated text.
- [x] Show how a project checks who handles native actions while the app is active. Preserve platform-handled events through app routing and any input filters. If a standalone app needs to own selected shortcuts, route them through the existing project or platform integration and verify that each fires once. Describe the effect of exclusive input grabs and filters that consume events before global handlers. Verify shortcuts in the actual launch mode, including gameplay and paused or modal screens. [Launcher dispatcher](https://github.com/CardputerZero/launcher/blob/master/ext_components/cp0_lvgl/src/cp0/cp0_keyboard_lvgl_input.c)
- [x] Compare the official Template, Launcher/LVGL, and standalone Linux input paths. For projects using the Launcher's CP0 backend, describe `LV_EVENT_KEY` for ordinary LVGL focus handling and `LV_EVENT_KEYBOARD` with `key_item` for physical codes, translated text, and key state. Document `key_code`, `semantic_key`, `utf8`, and `key_state` against the project's checked-out revision. Keep the raw-input recipe diagnostic and show how to identify the onboard device and observe press, release, repeat, and resolved values at the relevant layers. [Official Template](https://github.com/CardputerZero/Template) · [Launcher input contract](https://github.com/CardputerZero/launcher/blob/master/docs/current-implementation-and-components.md#input-delivery-contract) · [Launcher keyboard header](https://github.com/CardputerZero/launcher/blob/master/ext_components/cp0_lvgl/include/keyboard_input.h)
- [x] Give each recipe a stable heading and a few concrete input sequences with expected outcomes. Include a short troubleshooting table with the first thing to inspect. For bare `F` moving the caret instead of typing, check input focus and context. For missing `SYM` punctuation, check whether the app uses translated text. For a double move, check parallel event handlers. For lost volume or brightness, check the filter and shortcut owner in the actual launch mode. For stuck movement, check releases and focus transitions.

### Suggested gamepad controls

- [x] Use the built-in Tank game as the one-button example. Its bare `F/X/Z/C` keys steer, and `Space` fires during play or restarts after a win or loss. Extend that layout with a suggested right-hand action cluster for games that need more buttons. [M5Stack Tank controls](https://docs.m5stack.com/en/compute/cardputerzero/usage#tank)

| Gamepad role | Physical key | Suggested use |
|---|---|---|
| D-pad | `F` ↑, `X` ↓, `Z` ←, `C` → | Move or navigate |
| A | `Space` | Primary action, such as fire or jump |
| B | `J` | Secondary action, such as dodge or fire |
| X | `K` | Interact or reload |
| Y | `L` | Special ability or swap item |
| Start / Confirm | `Enter` (`OK`) | Start a game or confirm a menu choice |
| Pause / Back | Short `Esc` | Pause during play or go back in menus |

- [x] Present the extra buttons as optional defaults. Show only the actions the game uses and label them with the physical keys in its controls screen. Route the bare game keys in gameplay, keep native `Fn` shortcuts and long `Esc` available where supported, and respect the project's existing remapping options.
- [x] Offer WASD as an alternate D-pad preset for PC-style controls. Use bare `W` ↑, `S` ↓, `A` ←, and `D` →. Keep the Tank-style preset as the default and show the active preset in the controls screen. Preserve `Fn+W` for previous track where supported, `Fn+A` for mute, and `Fn+S` / `Fn+D` for volume down/up. [Official Zero key specifications](https://raw.githubusercontent.com/CardputerZero/cardputerzero.github.io/main/docs/en/CP0_keys.md)

## 3. Package the agent skill and make it discoverable

- [x] Create `skills/cardputer-zero-keyboard/SKILL.md` with Agent Skills `name` and `description` frontmatter. Make the description trigger for implementing, porting, reviewing, or debugging Zero keyboard support in apps and games. Put the context-sensitive navigation rule, `SYM` support, and native-action preservation in the entry point so agents see them immediately. Have the skill identify the target board and current input backend before selecting a recipe, and point game projects to the suggested gamepad controls. Link the two bundled references using relative paths. [Agent Skills specification](https://agentskills.io/specification)
- [x] Give `SKILL.md` a short triage path. Confirm the board from the project's build or dependency files, find the existing input entry point, then identify whether the affected screen is navigation, text entry, or gameplay. Include search terms such as `LV_EVENT_KEYBOARD`, `cp0_keyboard_`, `LV_EVENT_KEY`, `EV_KEY`, and `M5Cardputer`, with a note on what each match tells the agent. Ask agents to check the project's installed headers or pinned source before choosing API calls. Link directly to the relevant recipe or key table, keeping enough guidance in the entry point for simple reviews. [Agent Skills progressive disclosure](https://agentskills.io/specification#progressive-disclosure)
- [x] Expand `README.md` with the Zero quick start, links to the reference and official documentation, and instructions to copy the entire skill folder into the consuming agent's configured directory. Show `.agents/skills/cardputer-zero-keyboard/` as a project installation example and include an invocation prompt. Link `cardputer-keyboard-reference/README.md` as the ADV reference and point readers to its existing Arduino sketches. [Official Template skill layout](https://github.com/CardputerZero/Template/tree/main/.agents/skills)

## 4. Validate the skill and recipes

- [x] Run the Agent Skills validator on `skills/cardputer-zero-keyboard`, copy the folder to a temporary project, and resolve its relative references from there. Check README links and run `git diff --check`. Check the shell commands and run the pinned Launcher keyboard contract on the host. The raw diagnostic session is part of the hardware pass.
- [x] Exercise three representative requests with the copied skill in fresh contexts using prompts that omit the expected fixes. A menu port should use bare `F/X/Z/C`. A text-entry change should preserve those letters, emit the documented `SYM` output once per press, and allow `Fn` arrow editing. A game change should handle held and released movement and preserve volume and brightness while gameplay owns focus. Inspect the results for reliance on ADV APIs, duplicate actions, swallowed shortcuts, and stuck held state. Record the files each agent needed to open and any extra investigation it needed. Run the same prompts with and without the skill when practical, and use the comparison to simplify routing or clarify a missed rule.
- [ ] On the Zero, try the Tank-style movement and action together. Hold a direction and press `Space`, try two directions and `Space` if the game supports diagonals, and verify that movement continues until its own keys are released. Try the optional face buttons during movement, check that native `Fn` actions do not also fire a game action, and verify short `Esc` pause separately from long `Esc` return to Home where the runtime supports both.
- [ ] With the WASD preset active, check all four bare directions and verify that `Fn+W`, `Fn+A`, `Fn+S`, and `Fn+D` never move the player. Confirm that each supported native action still works.
- [ ] Walk the 46-key table on a stock Zero when available. Check press and release for every physical key and verify the expected base output, shifted output, blue `SYM` legend, and documented `Fn` action where assigned. Test hold, one-shot reset, lock, and unlock for `SYM`, `Shift`, and `Fn`. Exercise `Ctrl` and `Alt` independently with a letter chord and verify each release clears the modifier. Spot-check combinations such as `Ctrl+Shift` and record other modifier interactions when observed. Verify native shortcut effects in menus, text, and gameplay where they apply. Record the OS image, app launch mode, and results. Keep simulator results and pending hardware checks explicit.

### Verification results

The 46-row reference was checked against the pinned V5 base, SYM, and Fn maps and the host XKB US layout. The copied skill passed validation and its relative links resolved. The pinned Launcher keyboard contract passed on the host.

Fresh menu, text-entry, and game trials each found the applicable recipe using the copied skill and identified the required routing. A text-entry baseline using public sources also solved the main case and required checking upstream code for symbol delivery and the LVGL keypad fallback. The trials informed the notes on press versus release, injected text, and scoped keypad interception.

Physical Zero checks are pending.
