# Vibecoding Games with OpenCode — Setup

Do this **before** the workshop. About 5 minutes.
You install two things. Your agent builds the game project.

---

## 1. Node (the only real prerequisite)

**macOS:** `brew install node` (no Homebrew? <https://brew.sh>)
**Windows:** installer from <https://nodejs.org> (LTS)
**Linux:** `sudo apt install -y nodejs npm` or nvm

```sh
node -v      # need v20.19+ ; v22.x is ideal
```

Also make sure `git` exists (`git --version`) — it's used once to fetch Phaser's docs for the agent.

---

## 2. OpenCode

```sh
curl -fsSL https://opencode.ai/v2/install | bash
opencode --version
```

- macOS alternative: `brew install anomalyco/tap/opencode-v2`
- Windows: download the standalone CLI binary from <https://opencode.ai/v2/docs/> (npm/brew aren't supported there)

If `opencode` isn't found, add the installer's bin dir (usually `~/.opencode/bin`) to `PATH` and reopen the terminal.

---

## 3. Connect a model

```sh
mkdir -p ~/games && cd ~/games
opencode
```

1. `/connect` → pick a provider you already have.
2. `/models` → pick a strong coding model. Games are long files with interlocking state; cheap/fast models will fight you all session.
3. No key? Choose any model with **`free`** in the name. Fine for the exercises.

---

## 4. Make an empty folder and hand it to the agent

That's the whole setup. The scaffolding is the first exercise.

```sh
mkdir -p ~/games/my-game && cd ~/games/my-game
opencode
```

Paste this as your first message:

> Build a browser game in this empty folder using **Phaser 4.2.1 + Vite + TypeScript**.
> Do the setup yourself and never run an interactive command that waits for input.
>
> 1. `npm init -y`, then `npm i phaser@4.2.1` and `npm i -D vite typescript`.
> 2. Create `index.html`, `src/main.ts`, `tsconfig.json`, and one scene per file in `src/scenes/`.
> 3. Run this to install Phaser's official agent skills, then read them before writing game code:
>    `git clone --depth 1 https://github.com/phaserjs/phaser /tmp/phaser && mkdir -p .opencode/skills && cp -r /tmp/phaser/skills/. .opencode/skills/`
> 4. Write `AGENTS.md` saying: Phaser 4 APIs only, skills in `.opencode/skills` are the source of truth, one scene per file, typed game state, Arcade physics, assets in `public/`, the game must boot with no console errors after every change.
> 5. Build a minimal playable loop, run `npm run dev`, and give me the URL.

Two things to watch over its shoulder:

- If it tries `npm create @phaserjs/game`, stop it — that command is interactive and will hang the agent. The `npm init` route above is deterministic.
- If step 3 fails, the agent will silently write Phaser 3 code. Check `ls .opencode/skills` yourself.

---

## 5. Verify

- `npm run dev` prints a localhost URL and the game actually plays.
- `ls .opencode/skills | wc -l` → **28**
- Ask the agent: *"What Phaser version is this, and which scenes exist?"* It should say 4.2.1 and name your files. If it guesses, the skills aren't loaded.

---

## If the agent fumbles the setup

Run these yourself and let the agent take over after:

```sh
npm init -y
npm i phaser@4.2.1
npm i -D vite typescript
git clone --depth 1 https://github.com/phaserjs/phaser /tmp/phaser
mkdir -p .opencode/skills && cp -r /tmp/phaser/skills/. .opencode/skills/
```

Then re-send step 4, starting at "write AGENTS.md".

---

## Bring

- Laptop + charger
- One line: a game idea ("vampire survivors but it's a barista")
- The setup above working

No idea? We'll have a list.
