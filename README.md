<p align="center"><img src="pictures/doorlamp.png" width="96" height="96" alt="doorlamp"></p>

<h1 align="center">doorlamp</h1>

<p align="center"><strong>The fix for the human attention bottleneck: ten parallel agents, seven different projects, only one human to keep track.</strong></p>

<p align="center">doorlamp is <em>not</em> a harness or a CLI wrapper. It is an attention layer:<br>it watches the agents you already run and shows you only what needs you.</p>

Each agent stops when it needs an answer, often in a window you are not looking at, and its work stops with it. doorlamp brings you only what needs you, and what holds up other work comes first. Answer it there, and the agent goes on.

doorlamp is a Windows program that watches the coding agents working on your PC. Their questions, permission requests and finished work come to one list.

![Home](pictures/home.png)

## What it does

- **Sorts what needs you** into now, soon and any time, and says why each item stands where it does.
- **Shows every agent it can see**: working, waiting for you, stopped or finished. When it cannot read something, it says so.
- **Opens one item whole**: the question, its choices, and where it came from.
- **Keeps a lamp in the tray** whose picture changes when an agent waits for you.

![Needs you](pictures/needs-you.png)

![One item](pictures/one-item.png)

## Download

Get the zip from the [latest release](../../releases/latest). No installer, no administrator rights.

## First start

1. Unpack the zip into a folder of your own and open `doorlamp.exe`.
2. The program is not signed, so Windows may show a blue box, "Windows protected your PC". Press "More info", then "Run anyway".
3. The first page lists the agent programs it found. Leave the view on "Everything" and press "Not now" to change nothing. If there is none to connect, the button is "See what needs you".
4. To try it before connecting anything, press "Look around with invented data" on the first page. "Leave the demo" ends it.
5. To let your agents ask you through doorlamp, connect their program in Settings. It shows what it will change and keeps a copy of each file.

On Windows 11, Smart App Control can block unsigned programs.

What comes next is in the [roadmap](ROADMAP.md).

Closing the window leaves doorlamp in the tray. To end it, choose "Quit and stop watching" in the tray menu.

## What it works with today

Built around terminal multiplexers like herdr or Rex. It sees Claude Code sessions in any terminal. Codex and Hermes can bring you their questions through a tool it gives them. To answer from doorlamp, connect it in Settings.

## What it never does

- It sends no telemetry.
- It opens no connection beyond your PC by itself. Optional features that send something out, such as a language model or a message to your phone, are off until you turn them on.
- It writes nothing outside its own folder, unless you connect a program or turn on a switch for it.

## License

Free to use, for personal and commercial work. All rights reserved, no redistribution: see [LICENSE.md](LICENSE.md). Parts made by others: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
