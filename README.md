# Snake in Blood

A classic Snake game for the terminal, written in [Blood](https://github.com/anomalyco/blood) (v0.0.28) with [`pkg/tui`](https://github.com/anomalyco/blood/tree/dev/pkg/tui). No C or Rust game code — just Blood files, a package manifest, and a lockfile.

The board is a 24 × 16 grid rendered with truecolor tiles, a rounded frame, a score/best header, and a status line. Food is placed with a seeded xorshift PRNG so it never lands on the snake.

```text
                SNAKE   SCORE 0   BEST 0
               ╭────────────────────────────────────────────────╮
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               │                                                │
               ╰────────────────────────────────────────────────╯
                Arrows/WASD move | P pause | R restart | Q quit
```

In a real terminal the empty cells are checkerboard navy tiles, the snake fades from dark green tail to bright green head, and the food is a red tile.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys or `W` `A` `S` `D` | Turn up / left / down / right |
| `P` or `Space` | Pause / resume |
| `R` | Restart the round (keeps your best score) |
| `Enter` | Restart after a game over or win |
| `Q`, `Esc`, or `Ctrl+C` | Quit |

Turns are queued for the next tick and checked against both the current and queued direction, so you can't accidentally reverse into yourself by mashing two keys between ticks.

## Rules

- Start with a length-3 snake in the center, heading right.
- Eating red food grows the snake by one segment and adds one point.
- Hitting a wall or any non-tail body segment ends the round. Moving into the cell the tail is just leaving is legal.
- Filling the entire 24 × 16 board with the snake wins the game.
- The game advances every 120 ms. The best score is kept across restarts for the session.

## Requirements

- Blood 0.0.28 with the native build prerequisites (Clang/LLVM, linker, and platform SDK; on Windows, MSVC Build Tools + Windows SDK).
- A modern terminal with truecolor support is recommended (Windows Terminal, iTerm2, kitty, Ghostty, etc.).
- The TUI dependencies (`tui`, `terminal`, `ui.tokens`, and their transitive packages) are pinned in `package.lock` and fetched automatically by Blood's package manager on first check/build/test.

## Build and run

```sh
cd blood-snake
blood pkg lock     # only needed if the lockfile is missing or deps changed
blood build        # produces ./snake.exe on Windows, ./snake on macOS/Linux
./snake.exe
```

Or run directly:

```sh
blood run
```

Development checks:

```sh
blood check
blood lint
blood test
```

The game needs a real terminal; when stdin/stdout is redirected, `tui.run` refuses to open the terminal and exits non-zero.

## Project layout

| File | Purpose |
| --- | --- |
| `game.blood` | Pure game rules: grid, snake state, input queueing, movement, collisions, food spawning, win/lose, pause, restart. Includes unit tests. |
| `main.blood` | Terminal UI (`draw`), message update (`update`), keyboard handling (`on_key`), the background tick loop, and TUI/input tests. |
| `package.blood` | Package manifest: entry `snake.main`, `tui` / `terminal` / `ui.tokens` deps, FFI grant. |
| `package.lock` | Pinned dependency commits and hashes. |

## How it works

- **Rules (`snake.game`)**: the snake is a tail-first `Vec<Point>`; a tick pushes a new head and drops the tail unless food is eaten. The state enum has `Playing`, `Paused`, `GameOver`, and `Won` phases.
- **Drawing**: `draw` builds a `tui.View` once per frame: a centered column with a header rich-text row, a rounded board, and a footer status row. Each board cell is two spaces with a background color, so every cell is a roughly square colored tile. The TUI runtime diffs frames, so only changed cells are sent to the terminal.
- **Timer**: `main` starts one background task with `fork` that sleeps 120 ms, sends `Msg.Tick` to a channel, and wakes the TUI loop with the wake channel's waker. `update` ignores ticks unless the game is `Playing`. When the UI quits, the channel is closed, the ticker is joined, and the channel is released.
- **Tests**: `blood test` runs 17 tests without needing a terminal. `tui.TestApp` renders frames into memory and checks the HUD, footer phases, truecolor cell encoding, keyboard controls, and timer behavior.
