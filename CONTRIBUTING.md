# Contributing

Thanks for considering a contribution — this project is meant to grow into
the first module of a larger open-source network security learning platform,
so improvements are genuinely welcome.

## Ways to contribute

- **Bug reports** — open an issue with the step number, what you expected,
  and what actually happened. A screenshot helps a lot.
- **New scenarios** — a DNS lookup walkthrough, a plaintext-HTTP-vs-HTTPS
  comparison, an ARP-spoofing-in-progress mode, etc.
- **Content fixes** — corrections to the SOC Analyst View text (attack names,
  tool names, terminology) are especially welcome from anyone working in a SOC.
- **Accessibility / mobile** — layout and keyboard-navigation improvements.

## Project structure

This is intentionally a single dependency-free file:

```
osi-model-explainer/
├── index.html      # everything — markup, styles, and logic in one file
├── README.md
├── LICENSE
├── CHANGELOG.md
└── docs/
    └── screenshot.png
```

There's no build step and no package manager. Open `index.html` directly in
a browser to develop — just refresh after each change.

## Making a change

1. Fork the repo and create a branch: `git checkout -b fix/short-description`
2. Make your change in `index.html`.
3. Test manually by clicking through all 15 steps (encapsulation →
   transmission → decapsulation) and confirming the layer highlighted on the
   left/right stack matches the step description and the SOC panel content.
4. Commit with a clear, conventional message, e.g.:
   - `fix: correct receiver-side layer order in decapsulation`
   - `feat: add DNS lookup scenario`
   - `docs: update README screenshot`
5. Open a pull request describing what changed and why.

## Editing the layer data

All layer content (names, header tags, plain-language descriptions, and the
SOC Analyst View text) lives in the `LAYERS` array near the top of the
`<script>` block in `index.html`. Each entry looks like:

```js
{n:4, id:'tran', name:'Transport', fn:'TCP · Port 443', color:'var(--l4)', tag:'TCP:443',
  encapDesc:'...',
  decapDesc:'...',
  soc:{ visible:'...', attacks:'...', tools:'...' }
}
```

Keep `encapDesc`/`decapDesc` to one or two sentences, plain language, no
jargon that isn't explained. Keep each `soc` field to a single sentence where
possible — it's meant to be scannable, not a textbook paragraph.

## Code style

- No frameworks, no build tools, no external JS dependencies — keep it a
  single file anyone can open and read top to bottom.
- CSS custom properties (`--l1` … `--l7`) drive all layer colors — reuse
  them rather than hardcoding hex values.
- Vanilla JS, no `innerHTML` with unescaped user input (the message input is
  rendered via `textContent`, not `innerHTML` — keep it that way).
