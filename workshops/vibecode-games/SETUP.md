# Vibecoding Games with OpenCode

One hour, no build step, no framework, no Node. You install OpenCode, connect a model, and prompt.
Every game is a single `index.html` you double-click to play.

## 1. OpenCode

```sh
curl -fsSL https://opencode.ai/v2/install | bash
opencode --version
```

**Windows:** standalone CLI binary from <https://opencode.ai/v2/docs> (npm/brew unsupported).

If the command isn't found, add `~/.opencode/bin` to `PATH` and reopen the terminal.

## 2. Connect a model

```sh
mkdir -p ~/games/my-game && cd ~/games/my-game
opencode
```

`/connect` → pick a provider. `/models` → pick a strong coding model.
No key? Choose any model with **`free`** in the name.

## 3. Paste one prompt

> Build a complete, playable game as a **single `index.html`**. No libraries, no npm, no build step,
> no external URLs — it must run by double-clicking the file.
>
> - Vanilla JS + `<canvas>`. Inline `<script>`, no ES modules (`file://` blocks them).
> - Fixed-timestep game loop with `requestAnimationFrame`, delta clamped to avoid tunnelling.
> - Keyboard + mouse/touch input. 800×600 internal resolution, scaled to fit the window.
> - Score, a game-over state, and restart on `R`. No `alert()`.
> - All art drawn with canvas primitives or CSS. No `fetch()` — `file://` blocks it.
> - Save these rules to `AGENTS.md`, then build the game.

## 4. Play, then iterate

Open `index.html`. Then keep prompting:

> The jump feels floaty — double the gravity and add coyote time.
> Make the enemies spawn faster every 10 points.
> Add a screen-shake when the player dies.

This loop is the workshop: change, refresh, change, refresh.

## 5. What good looks like

- It opens and plays with no console errors
- `AGENTS.md` exists and the agent follows it
- One file — no `node_modules`, no build output

## If the agent fumbles

- Blank page → open the browser console (Cmd/Ctrl+Shift+J) and paste the error back into OpenCode
- It wrote several files or added a framework → "Undo that. One `index.html`, no dependencies."
- It needs images/audio it can't load → "Draw it with canvas instead."

---

**Bring:** laptop, charger, one game idea ("flappy bird but it's a barista").
No idea? We'll have a list.
