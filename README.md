# DXB Creative Tech Club

Website: https://kingstut.github.io/dxb-creative-tech-club/ (source: `index.html`)

Workshop handouts and setup instructions. One folder per workshop.

| Workshop | Stack | Setup |
| --- | --- | --- |
| Vibecoding Games (1 hr) | OpenCode + vanilla HTML canvas | [Setup](workshops/vibecode-games/SETUP.md) |

More coming — this repo is reused for each session.

## Reading

- [Open Language Models](https://natolambert.com/slides/2026/harvard/lecture#62) — Nathan Lambert, guest lecture, CS 2881R AI Safety at Harvard (Oct 2026)

## Adding a workshop

```sh
mkdir workshops/<slug>
# add SETUP.md, then add a row to the table above
```

Keep each `SETUP.md` self-contained: prerequisites, the install commands, one verification
step, and a fallback for anyone whose machine fights back.
