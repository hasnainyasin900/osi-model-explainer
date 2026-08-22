# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.3.0] — 2026-08-22

### Added
- **Networking Essentials accordion** — a new collapsible section covering
  the core networking knowledge a SOC beginner needs beyond OSI itself:
  1. Common Ports & Protocols Cheat Sheet (12 ports, encryption status, SOC relevance)
  2. Private vs Public IP Addressing (RFC1918 ranges + why a private source IP from the internet is a red flag)
  3. Key Network Devices & What Each One Sees (router, switch, firewall, IDS/IPS, proxy, SIEM)
  4. Encrypted vs Unencrypted Protocols (Telnet→SSH, FTP→SFTP, HTTP→HTTPS, SMTP→SMTPS)
  5. ICMP & Ping (diagnostics, ping floods, smurf attacks, ICMP tunneling)
  6. DNS Basics & Common DNS Attacks (record types, spoofing, tunneling, typosquatting)
  7. NAT — Why It Matters for Investigations
- Data tables and device cards reuse the existing dark theme and layer-color
  system for visual consistency with the rest of the page.
- On narrow screens, wide tables (ports, IP ranges) scroll horizontally with
  a visible "swipe to see more" hint instead of clipping content.

## [1.2.0] — 2026-08-21

### Added
- **TCP vs UDP deep dive** — a dedicated infographic section covering the
  Transport layer in detail:
  - Side-by-side comparison cards (connection-oriented vs connectionless,
    reliable vs best-effort, ordered vs unordered, header size, typical
    protocols that use each one).
  - A proportional header-field diagram showing exactly why a TCP header
    (≥20 bytes: ports, sequence/ack numbers, flags, checksum, options) is
    heavier than a UDP header (8 bytes: ports, length, checksum).
  - A 3-way handshake diagram (SYN → SYN-ACK → ACK) next to UDP's
    connectionless "just send it" behavior.
  - A SOC Analyst angle for each protocol — SYN floods and half-open
    connections for TCP; UDP floods and DNS/NTP amplification/reflection
    attacks for UDP, plus what a SOC actually watches for each.
  - Fully responsive: on narrow screens the header-field diagram switches
    to a horizontally-scrollable layout instead of truncating labels.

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
