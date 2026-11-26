# Terminals and Code Editors

## Terminals

A terminal is one big text area, so Hunch has to work out which part of the screen is "the field"
you're typing in. It recognizes two kinds of input:

- **AI agent prompts** (Claude Code, Gemini CLI, Codex, Aider): the boxed or marked input line these
  tools draw. Hunch suggests prose there, as in any chat box, and Write for me writes prompts.
- **The shell prompt** (zsh, bash, fish): Hunch suggests **valid shell commands**.

Everything else on screen (output, menus, an editor or pager running in the terminal, an ssh session)
counts as no field, and nothing is suggested.

### Suggest shell commands

Per terminal app, under **Apps & Sites → Suggest shell commands**:

| Mode | Behavior |
|---|---|
| **Automatic** (default) | The window title decides. A shell gets shell commands, an AI agent gets prompt suggestions, any other program gets none. When the title names nothing recognizable, the screen decides. |
| **Always** | Only shell commands, at the shell prompt. Agent prompts get none. |
| **Never** | Only agent prompts. The shell prompt gets none. |

At a shell prompt, Tab stays with the shell for its own completion. **→** takes the next word of a
suggestion and **⌥→** (or ⌥Tab) the whole command.

### Where shell suggestions come from

1. **Your shell history** first: the newest matching command you ran, with duplicates removed and
   commands holding secrets left out.
2. Otherwise **the local model**, prompted with the prompt line and the screen lines above it, then
   checked before it's shown:
   - every command word must name something your login shell knows (a command on `PATH`, an alias or a
     function, read once by running your shell and refreshed every 10 minutes);
   - the command must parse (`zsh -n`, which checks syntax without running anything; the command is
     passed as an argument, never spliced into a script);
   - risky commands are never proposed by the model: `rm -rf`, `sudo`, force pushes, piping a download
     into a shell, and similar.

Hunch never runs a suggested command. It only types it, and you press Return.

### Supported terminals

| Terminal | Support |
|---|---|
| Terminal, iTerm2, Ghostty, cmux | The screen text is read through Accessibility, and the prompt is found in it. |
| Warp | Its input is a real text field and is read like any other. |
| kitty, Alacritty, WezTerm | Not supported: they don't expose their text to Accessibility, so there is nothing to read. |

To draw the ghost in the right font, Hunch reads the terminal's font from its own preferences
(Terminal and iTerm2 profiles), since terminals don't report it through Accessibility.

## Code editors

Code editors (Xcode, VS Code and editors built on it, Zed, Sublime Text, Nova, JetBrains IDEs) are
**off by default**. Turn one on under **Apps & Sites**. Once on:

- **→** takes the next word. Tab stays with the editor, for indenting and the editor's own
  completions.
- Hunch tells the parts of an editor apart from the accessibility details of the focused element:
  - **source buffers** get code completions, with no autocorrect capitals or punctuation;
  - **prose inputs** (commit message, find and replace, the command palette) are handled like any
    text field;
  - **AI chat or composer boxes** are prose, and Write for me writes prompts there;
  - **the integrated terminal** is skipped.
- Autocorrect never touches identifiers (`snake_case`, `camelCase`), paths, inline code between
  backticks or code blocks.
- Dictation doesn't learn fixes in code editors.

Code completions are a side effect of a general text model, not a coding assistant. They're most
useful for comments, strings and repetitive lines.
