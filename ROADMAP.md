# Roadmap

What is planned and what was decided against. What the program does today is in the [README](README.md).

## Next, in this order

1. **Windows notification** when something needs you and the window is hidden, with "say what it is about" off by default for lock screens.
2. **An alert when an agent goes quiet**, with its last command.
3. **Counts at the top of every screen** (at work, quiet, for you) and **plan limits as small bars** in the side list.
4. **Old items in groups** in the window.
5. **Bring the session's terminal forward** from an item.
6. **What changed**: a read-only list of files with their diff on an item, so "done" can be judged in place.
7. **Plan review**: read an agent's plan, approve it or send it back.
8. **Works with more programs**: more terminal multiplexers, chosen by a field in Settings, and a hook for Codex so its sessions are read. Marking an answer that cannot arrive before it is sent.
9. **Stopping an agent** from an item.
10. **"Allow always"** for a permission, and rules for commands that are always safe.
11. **Previews of pages**: a still thumbnail of a linked local page on its card. Until then a page can name its own preview picture.
12. **Paste a picture into an answer.**
13. **Dictation**, maybe.

## Later

- A small answer card over any app, instead of the full window.
- A phone push per question, with answer buttons.
- A live page inside the window.
- Several computers in one list; teammates.
- Quiet hours by the clock; mute one agent; no alert for what is already on screen; hide items while the screen is shared; the day as lanes per agent; cost per agent; own sound files; swipe answers on the phone; interface languages; widgets.

## Decided against

- **Starting agents.** The program watches agents that run elsewhere and brings you what needs you. It does not start them, give them worktrees or merge their work.
- Code signing, for now. Windows shows its warning for an unsigned download at first start.
