# teleprompt

A terminal teleprompter for zsh. Pipe text into it and it scrolls on screen at reading speed, with the line you're on highlighted. Handy for reading notes during meetings, especially output from a Claude skill.

Text starts scrolling as soon as it arrives, so you can pipe in output that's still being generated.

****<img width="2602" height="1220" alt="image" src="https://github.com/user-attachments/assets/473525a3-3ff9-4e1f-bbca-81ec8ea65f4a" />


## Install

```zsh
mkdir -p ~/.local/bin
mv ~/Downloads/teleprompt ~/.local/bin/
chmod +x ~/.local/bin/teleprompt
```

If `~/.local/bin` isn't on your PATH yet:

```zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Requires zsh (the default shell on macOS). No other dependencies.

## Usage

```zsh
some-command | teleprompt [options]
teleprompt [options] FILE...
```

Examples:

```zsh
claude -p "/my-skill ..." | teleprompt              # defaults: 150 wpm, normal size
claude -p "/my-skill ..." | teleprompt -w 120 -s 2  # slower, double-size text
teleprompt -p notes.md                               # from a file, start paused
cat agenda.md talking-points.md | teleprompt -c 5    # 5-second countdown
```

## Options

| Option | Default | Description |
|---|---|---|
| `-w`, `--wpm N` | 150 | Reading speed in words per minute. Each line stays up as long as its words take to read, so short lines move faster. |
| `-s`, `--size N` | 1 | Text size: 1 = normal, 2 = double. In kitty, 1–7. |
| `-e`, `--eye PCT` | 35 | Where the current line sits, as % from the top. Upcoming lines show below it. |
| `-m`, `--margin N` | 4 | Left/right margin in columns. |
| `-c`, `--countdown N` | 3 | Seconds to count down before scrolling starts. |
| `-p`, `--paused` | off | Start paused; press space to begin. |
| `-r`, `--raw` | off | Keep markdown symbols instead of cleaning them up. |
| `-n`, `--no-status` | off | Hide the status bar at the bottom. |
| `-h`, `--help` | | Show help. |

## Keys while running

| Key | Action |
|---|---|
| `space` / `p` | Pause / resume |
| `↑` / `+` | Faster (+10 wpm) |
| `↓` / `-` | Slower (−10 wpm) |
| `→` / `j` | Skip ahead one line |
| `←` / `k` | Go back one line |
| `]` / `[` | Bigger / smaller text |
| `g` | Jump to the start |
| `q` | Quit |

## What you'll see

- The line to read now is bold, with a `▸` marker.
- Lines you've already read turn grey; upcoming lines show below in normal text.
- The status bar shows play/pause state, speed, size and your position.
- At the end you'll see `— END —`. If the input is still coming in, you'll see `… waiting for more text` until it arrives.

By default, markdown is cleaned up so it reads naturally: `#` headings, `**bold**`, backticks and `---` rules are stripped, and `-` / `*` list items become `•` bullets. Use `--raw` to turn this off.

## Text size and terminals

Big text depends on what your terminal supports:

- **macOS Terminal, xterm, Konsole:** size 2
