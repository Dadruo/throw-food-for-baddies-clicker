# Throw Food For Baddies – auto clicker

A tiny Windows clicker for the Roblox game
[Throw Food For Baddies](https://www.roblox.com/games/89727004942007/Throw-Food-For-Baddies).
It watches only the Roblox window (on any monitor), clicks when something needs clicking, then puts
your mouse and your focused window back, so you can keep working on another screen.

Unofficial fan tool, not affiliated with the game's developers or with Roblox.

| Action (each can be switched off) | What it does |
|---|---|
| Click the 2X button | finds the gold 2X button anywhere in the window and clicks it |
| Throw at the top | follows the slider on the throw bar and clicks just before it reaches the top (20) |
| Skip result screens | double-clicks the centre of the "Click to continue" screens after a throw |

Leave the game's own **Auto** setting **OFF**: with Auto ON the game throws by itself at a random moment.

No install, no dependencies: one small exe built with the C# compiler that ships with Windows.
Low CPU use (~0.5 % on an 8-thread CPU, ~25 MB RAM): one full screenshot of the Roblox window per
second for the 2X button; in throw mode it only captures the small area of the in-game Auto button
and a 1 px column of the bar, 10 times a second.

## Build

Run `build.bat`. It produces `BaddiesClicker.exe` and runs the self-check.

## Use

1. Start Roblox. The window must be visible (not minimised); it can be on any monitor.
2. Open `BaddiesClicker.exe`, tick what you want, press **Start** or the hotkey (again to stop).
   The hotkey works from any window. Default **F6**; click **Hotkey** and press any key or
   combination (e.g. Ctrl+F8) to change it.

**Click early by (ms):** the click is sent this long before the slider reaches the top, to cover
the screen-capture and input delay. Raise it if throws land below 19, lower it if the slider is
already on its way down.

If the 2X button is not found (different resolution or UI scale), crop it from a screenshot
(only the inside of the gold circle) and save it as `2x.png` next to the exe; it overrides the
built-in one.

Command line (for debugging): `--test` self-check, `--find screenshot.png` shows what would be
detected, `--trace` records the slider movement without clicking, `--lead N` sets the default delay.

## Notes

- While it clicks, it briefly takes focus. Keystrokes typed in that ~0.3 s may land in Roblox.
- If your focused window runs as administrator, Windows will not let focus return to it.
- Automating input may break the game's or Roblox's rules. Use at your own risk.

## License

MIT, see `LICENSE`.

**Disclaimer:** this project is published only as a working demonstration (proof of concept). The author accepts no responsibility towards anyone for how it is used or for any consequences (e.g. account bans or terms-of-service violations). Use it entirely at your own risk.
