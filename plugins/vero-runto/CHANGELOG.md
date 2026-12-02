# Changelog

## 1.0.3 - 2026-12-02

### Changed

- **A command with hidden characters says so.** Where its Run button would be, the row
  reads *hidden characters: Run is off*, and Copy copies the command as it is with a
  toast saying it holds characters the terminal does not show. C1 control characters
  count as hidden too.
- A copy installed from somewhere else offers to remove the marketplace it came from only
  when that marketplace holds Vero plugins only.

### Fixed

- A settings line naming a copy that is not installed no longer pauses the plugin.
- Run on a reply drawn before the plugin paused runs nothing and says it is paused.
- A session, a turn and `/clear` go on even when Claude Code cannot save the plugin's
  state; `/vero-runto` is always there.

## 1.0.2 - 2026-11-24

### Changed

- **A command your rules deny says so.** Where its Run button would be, the row reads
  *Run denied by your rules*, so a row with only Copy no longer looks broken. Copy works
  as before.

## 1.0.1 - 2026-10-20

### Fixed

- **A refused run says why, in plain words.** When Claude Code refuses a button's command
  (auto mode cannot approve a press, a deny rule, or No in the dialog), the toast says so;
  the engine's reason, written for Claude, goes to the debug log only.

### Changed

- **The move row has four buttons.** After the old copy is removed, a fourth button
  removes the marketplace it came from, so nothing of it stays behind. A copy from
  VeroPlugins that finds an older copy of itself offers the same two removals.

## 1.0.0 - 2026-10-15

Click. Run. Done.

### New

- **[ Copy ]** and **[ Run ]** after every `! command` Claude suggests in a reply - on its
  own line, in a list, in a code block, or as `` `! command` `` mid-sentence.
- **Copy** puts the command on your clipboard, without the `!`, for any other terminal.
- **Run** asks *Run?* **Run** / **Cancel** in its own place, then runs the command through
  Claude Code's Bash tool: your permission rules apply, Claude Code asks you as it would
  for a command of its own, and the output goes to Claude, which answers.
- **[ Copy all ]** and **[ Run all ]** after a block of two or more commands: one line,
  `a && b && c`.
- A command your rules deny, or one holding hidden characters, gets no Run button.
- One run at a time; the row says *running…* until it ends.
- Replies without a command look exactly as they do without the plugin.
- Options in `/config`: `bashBlocks` (buttons on plain `bash` / `sh` / `console` blocks
  too, off by default) and `joinWith` (`&&`, `;` or newline for **all**).
- `/vero-runto` shows what it does and the options' current values.
- Installs from [VeroPlugins](https://github.com/GomelHawk/VeroPlugins), the one
  marketplace for every Vero plugin. A copy installed from anywhere else pauses and shows,
  above the prompt, the buttons that move it there.
