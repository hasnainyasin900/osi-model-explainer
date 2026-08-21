# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] — 2026-08-21

### Fixed
- Receiver-side decapsulation was walking layers in the wrong order
  (L7→L1 instead of L1→L7), so the highlighted layer, step description, and
  SOC Analyst View content didn't match what the packet visualization was
  actually showing at steps 9–15. Introduced a reversed layer lookup
  (`REV_LAYERS`) used only on the receiver side so the highlighted layer,
  narrative, and SOC content are always in sync with the visual state.

### Added
- `CONTRIBUTING.md` and this changelog.
- `docs/screenshot.png` for the README preview.

## [1.0.0] — 2026-08-21

### Added
- Initial interactive OSI model explainer: 15-step walkthrough covering
  encapsulation (sender, L7→L1), transmission across the wire, and
  decapsulation (receiver, L1→L7).
- Custom message input — any typed message flows through the visualization,
  including a live binary representation at the Physical layer.
- SOC Analyst View panel per layer: what's visible in logs/packet capture,
  common attacks at that layer, and the SOC tools/data sources used to
  monitor it.
- Auto-play, manual step controls, and keyboard navigation (arrow keys).
