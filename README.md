A small Windows tool with an anti-AFK, an auto clicker and a macro recorder in one window. It is written in Go with no dependencies and ships as a single .exe.

Unofficial tool. It is not affiliated with Mojang, Microsoft or any game.

Features
Anti-AFK

Does an action every N seconds, with random jitter on the timing.
Each action can be a small mouse jitter, a flick (a fast camera swing out and back), and/or a random key press from a list you choose.
Live feed shows what the next action will be and when it will happen.
Option to keep the PC and screen awake while running.

Auto clicker

Left, right or middle button, with a click interval and random jitter.
Starts and stops with F7.

Macro recorder

Records mouse movement, clicks, scrolling and key presses, with timing.
Reads raw mouse input, so camera turns in 3D games are captured even when the game locks the cursor.
Plays macros back with a loop count, a delay between loops and a start countdown.
Macros are plain text, so you can edit, save and load them.
Live feed shows the current step and the next one during playback.

Hotkeys
These work in any window.



Key
Action



F7
Start / stop the auto clicker


F8
Start / stop Anti-AFK


F9
Play / stop the macro


F10
Start / stop recording


Recording a macro

Click Record (F10) and switch to your game during the countdown.
Do your actions, then press F10 to stop. Stopping with F10 avoids recording a stray click on the button.
Press F9 to play it back.

Macro commands
One command per line. # starts a comment.



Command
What it does



wait 0.5
Pause, in seconds


key w 0.15
Press and release a key (hold time optional)


keydown w / keyup w
Hold or release a key


click left 0.05
Click left, right or middle (hold time optional)


mdown left / mup left
Hold or release a mouse button


move 30 -10
Move the mouse relative to where it is (use this for camera turns)


moveto 960 540
Move the mouse to a screen position


scroll 3
Mouse wheel, negative scrolls down


Key names: a-z, 0-9, f1-f24, space, shift, ctrl, alt, enter, tab, esc, left, up, right, down and more.
Tips and troubleshooting

Camera playback is slightly off: turn off "Enhance pointer precision" in Windows mouse settings.
Nothing happens in a game: if the game runs as administrator, Windows ignores input from a normal program. Click the Admin button in Amac to restart it as administrator.
Unknown publisher warning: the exe is not code-signed, so Windows shows this. You can sign it yourself or just choose to run it.

Build from source
You need Go 1.24 or newer.
go build -ldflags "-H windowsgui -s -w" -o Amac.exe .

You can cross-compile from Linux or macOS with GOOS=windows GOARCH=amd64.
Run the tests (they cover the macro parser and the recorder logic):
go test ./...

To rebuild the icon from icon_src.png, run python3 gen_rsrc.py (needs Pillow). It writes rsrc_windows_amd64.syso, which Go picks up automatically.
Disclaimer
Using auto clickers, macros or anti-AFK tools on online servers is against the rules of many games and can get your account banned. Use this only where it is allowed, such as single-player worlds. You use it at your own risk, and the authors are not responsible for bans or any other consequences.
License
MIT. See LICENSE.
