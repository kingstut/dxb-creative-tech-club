# Vibecoding Games with OpenCode

Five minutes of setup. You install two things — Node and OpenCode. Your agent builds the game.

## 1. Node

Required: the project is TypeScript + Vite, and Vite runs on Node. This one you install yourself —
it needs admin rights, so the agent can't do it for you.

```sh
# macOS
brew install node          # no Homebrew? https://brew.sh

# Linux
sudo apt install -y nodejs npm
```

**Windows:** installer from <https://nodejs.org> (LTS).

```sh
node -v        # need 20.19+; 22 LTS recommended
git --version  # used once, below
```

## 2. OpenCode

```sh
curl -fsSL https://opencode.ai/v2/install | bash
opencode --version
```

**Windows:** standalone CLI binary from <https://opencode.ai/v2/docs> (npm/brew unsupported).

If `opencode` isn't found, add `~/.opencode/bin` to `PATH` and reopen the terminal.

## 3. Connect a model

```sh
mkdir -p ~/games/my-game && cd ~/games/my-game
opencode
```

`/connect` → pick a provider. `/models` → pick a strong coding model.
No key? Choose any model with **`free`** in the name.

## 4. Paste one prompt

> Build a browser game here with **Phaser 4.2.1 + Vite + TypeScript**. Set it up yourself; never run
> an interactive command that waits for input.
>
> 1. `npm init -y`, `npm i phaser@4.2.1`, `npm i -D vite typescript`.
> 2. Create `index.html`, `src/main.ts`, `tsconfig.json`, and one scene per file in `src/scenes/`.
> 3. Install Phaser's official agent skills, then read them before writing game code:
>    `git clone --depth 1 https://github.com/phaserjs/phaser /tmp/phaser && mkdir -p .opencode/skills && cp -r /tmp/phaser/skills/. .opencode/skills/`
> 4. Write `AGENTS.md`: Phaser 4 APIs only, `.opencode/skills` is the source of truth, one scene per
>    file, typed game state, Arcade physics, assets in `public/`, game must boot clean after every change.
> 5. Build a minimal playable loop, run `npm run dev`, give me the URL.

**Watch for:** if it tries `npm create @phaserjs/game`, stop it — that command is interactive and will
hang the agent. And if step 3 fails, it will silently write Phaser 3 code.

## 5. Check

- `npm run dev` gives a URL and the game plays
- `ls .opencode/skills | wc -l` → `28`
- Ask: *"What Phaser version is this, and which scenes exist?"* → `4.2.1` and your file names

## If the agent fumbles setup

```sh
npm init -y && npm i phaser@4.2.1 && npm i -D vite typescript
git clone --depth 1 https://github.com/phaserjs/phaser /tmp/phaser
mkdir -p .opencode/skills && cp -r /tmp/phaser/skills/. .opencode/skills/
```

Then re-send step 4 from "Write `AGENTS.md`".

---

**Bring:** laptop, charger, one game idea. No idea? We'll have a list.
