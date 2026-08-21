# OSI Model Explainer — with a SOC Analyst's View

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](#running-it-locally)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-blueviolet.svg)](CONTRIBUTING.md)

An interactive, single-file HTML tool that shows exactly what happens to a message
as it travels through all **7 OSI layers** — from typing it in a browser to it
landing on a server, and back. At every layer it also shows a **SOC (Security
Operations Center) analyst's perspective**: what's actually visible in logs or a
packet capture at that layer, what attacks commonly target it, and what tools a
real SOC uses to monitor it.

Built as part of a "zero to hero" network security learning path — this piece
covers networking fundamentals before any security tooling, but frames every
layer with the security lens from day one.

**[Live demo →](#)** *(replace with your GitHub Pages link after publishing — see below)*

![OSI Model Explainer — encapsulation step showing the Presentation layer and its SOC Analyst View](docs/screenshot.png)

---

## Why this exists

Most OSI-model explainers are static diagrams. This one is meant to actually be
*used* while learning:

- Type your own message and watch it get wrapped (encapsulated), layer by layer.
- Step forward/backward, or auto-play the whole journey.
- At every layer, flip to the SOC view to connect "what this layer does" with
  "what a security analyst is actually looking at when this layer misbehaves."

That second part is the point — most people learn OSI and networking security
as two separate subjects. This tool ties them together at the exact moment
each layer's job is explained.

## How it works

The message goes through **15 steps**:

| Steps | Phase | What happens |
|---|---|---|
| 1–6 | **Encapsulation** (sender) | Layers 7→2 each add their own header: Presentation (TLS), Session (SES), Transport (TCP:443), Network (IP), Data Link (MAC) |
| 7 | **Encapsulation** (sender, Physical) | The full frame is converted into raw bits |
| 8 | **Transmission** | Bits travel across the wire/network to the destination |
| 9 | **Decapsulation** (receiver, Physical) | Bits are reassembled back into a frame |
| 10–15 | **Decapsulation** (receiver) | Layers 2→7 each strip their own header in reverse order, until the original message is delivered |

### Per-layer breakdown

| # | Layer | What it does | Header/tag added | SOC angle |
|---|---|---|---|---|
| 7 | Application | Your raw message — HTTP, DNS, SMTP live here | — | Full HTTP request visible; SQLi, XSS, CSRF, credential stuffing |
| 6 | Presentation | Encrypts/formats the data (TLS) | `TLS` | Payload encrypted, but SNI/cipher/cert metadata leak; TLS downgrade, rogue certs |
| 5 | Session | Keeps the conversation alive between client & server | `SES` | Session tokens visible; session hijacking, replay attacks |
| 4 | Transport | Segments data, adds port 443, ensures reliable delivery | `TCP:443` | Ports/flags visible; port scanning, SYN flood |
| 3 | Network | Adds source/destination IP for routing | `IP` | IPs/TTL visible; IP spoofing, BGP hijacking, DDoS |
| 2 | Data Link | Adds MAC address for the next physical hop | `MAC` | MAC/ARP visible; ARP spoofing, MAC flooding, VLAN hopping |
| 1 | Physical | Converts everything into raw bits/signal | `BITS` | Only link status visible; wiretapping, jamming, rogue APs |

Full text for every "visible in logs," "common attacks," and "SOC tools" entry
lives in the `LAYERS` array inside `index.html` — search for `soc:` to find
and edit them.

## Running it locally

No build step, no dependencies, no server required.

```bash
git clone https://github.com/<your-username>/osi-model-explainer.git
cd osi-model-explainer
# just open it
open index.html        # macOS
xdg-open index.html    # Linux
start index.html        # Windows
```

Or double-click `index.html` in your file explorer.

## Publishing it for others (GitHub Pages)

1. Push this repo to GitHub (steps below).
2. In your repo: **Settings → Pages → Source → Deploy from branch → `main` / `root`**.
3. Your live link will be `https://<your-username>.github.io/osi-model-explainer/`.
4. Paste that link back into this README where it says `(replace with your GitHub Pages link)`.

## Pushing this repo to GitHub

```bash
cd osi-model-explainer
git init
git add .
git commit -m "Interactive OSI model explainer with SOC analyst view"
git branch -M main
git remote add origin https://github.com/<your-username>/osi-model-explainer.git
git push -u origin main
```

(Create the empty repo on GitHub first — no README/license selected there,
since this folder already has them — then run the commands above.)

## Roadmap / ideas for contributions

- [ ] Add a second scenario (e.g. a DNS lookup, or a plaintext-HTTP vs HTTPS comparison)
- [ ] Add a "what if this layer is under attack" toggle that visually shows the attack happening
- [ ] Add real packet-capture-style hex dump view at Layer 1
- [ ] Mobile-first layout pass
- [ ] Add quiz mode at the end of the walkthrough

Issues and PRs welcome — this is meant to grow into the first module of a
larger open-source "zero to hero" network security learning platform.

## Repo metadata (for GitHub's "About" panel)

When you create the repo on GitHub, use:

- **Description:** Interactive OSI model explainer with a SOC analyst's view — type a message and watch it get encapsulated across all 7 layers, then decapsulated on the receiver, with real security context at every step.
- **Website:** your GitHub Pages URL once published
- **Topics:** `osi-model` `networking` `cybersecurity` `soc` `blue-team` `educational-tool` `javascript` `html-css-js` `no-dependencies`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report bugs, propose new
scenarios, or edit the per-layer content.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).
