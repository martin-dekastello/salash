# Keyboard input

The client reads keys from the outer terminal with crossterm, sends them to the server as
crossterm `KeyEvent`s, and the server turns them back into the bytes a legacy terminal would
send (`keys::encode`) before writing them to a tab's PTY. Programs in tabs therefore always see
legacy input, whatever protocol the outer terminal speaks.

## Kitty keyboard flags

Decided in [#69](https://github.com/martin-dekastello/salash/issues/69).

When the outer terminal supports the
[kitty keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/) (iTerm2 with
"Apps can change how keys are reported", kitty, Ghostty, WezTerm), `client.rs` pushes:

| Flag | Why |
|---|---|
| 1 `DISAMBIGUATE_ESCAPE_CODES` | Esc and Alt+key can be told apart. |
| 8 `REPORT_ALL_KEYS_AS_ESCAPE_CODES` | Enter, Tab and Backspace carry their modifiers. |
| 4 `REPORT_ALTERNATE_KEYS` | Shifted keys arrive as the shifted character. |

Flag 1 alone isn't enough. Under it, Enter/Tab/Backspace "still generate the same bytes as in
legacy mode", so Shift+Enter arrived as a plain `\r` and `encode` forwarded `\r`. Claude then
submitted the prompt where it should have inserted a newline (`ESC CR`). Terminal.app has no
kitty support, so salash stays in legacy mode there and it never had this bug.

Flag 8 needs flag 4 alongside it. With flag 8 every key comes as `CSI code;mods u`, and crossterm
0.29 reports Shift+a as `Char('a')` + SHIFT. With flag 4 the terminal adds the shifted key for
the current layout, and crossterm reports `Char('A')` (or `Char('!')` for Shift+1) with SHIFT
cleared, as in legacy mode.

Flag 2 (event types) stays off, so no release or repeat events are sent. `App::handle` still
ignores releases, as a guard.

### What flag 8 brings with it

- **Modifier-only presses.** Pressing Shift, Ctrl, Caps Lock, etc. alone is a key event
  (`KeyCode::Modifier`, `CapsLock`, …). `App::handle` drops them (`keys::is_modifier_only`).
  Without that, the Shift of Shift+G would close Help, cancel a confirm dialog, or be used up
  as the command after the prefix key.
- **Caps lock.** The terminal reports the key, not the text: with caps lock on, `a` comes as
  `Char('a')` with `KeyEventState::CAPS_LOCK`. `encode` swaps the case of letters when that
  state is set. Legacy input never sets it, so this changes nothing there.
- **Keypad keys** come as their own codes; crossterm maps them to the main keys with the
  `KEYPAD` state, and `encode` sends what the main keys send.

## Why not modifyOtherKeys, as tmux does

tmux solves the same problem with its `extended-keys` option and the `extkeys` terminal
feature, which asks the outer terminal for xterm's modifyOtherKeys (`CSI > 4;2 m`), so
Shift+Enter comes as `CSI 27;2;13~`. crossterm doesn't parse those sequences, and it does parse
the kitty ones, so salash uses kitty flags.

## Workaround if a terminal gets this wrong

In iTerm2, Settings → Profiles → Keys → turn off "Apps can change how keys are reported".
`supports_keyboard_enhancement()` then says no and salash uses legacy input. Shift+Enter then
only works if iTerm2 is set to send it as `ESC CR` (as Claude Code's `/terminal-setup` does).
