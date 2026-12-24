# Jinn & Muse — LangCore Live2D Studio Pack

## Option 1: Zero-deploy GitHub hosting (`?pkg=`)
Upload the contents of the root (`langcore.json`, `README.md`, and `characters/`) to a **public** GitHub repo (e.g. `lgbot0517/jinn-live2d-pack`), then open:

https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=lgbot0517/jinn-live2d-pack

Both **Jinn** (`#FF2D92`) and **Muse** (`#E86FA0`) will appear in the character switcher!

## Option 2: Self-host in LangCore Live2D Studio
Copy `studio-dropin/public/characters/*` and `studio-dropin/src/characters/*` into your `langcore-live2d-studio` clone, then run:
- `pnpm run check:packs`
- `pnpm run dev`
- Open `?char=jinn` or `?char=muse`
