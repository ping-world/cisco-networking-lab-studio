# ENARSI Lab Studio

A self-contained, offline single-file HTML web app for designing, validating, visualizing, and tracking **Cisco CCNP ENARSI (300-410)** practice and troubleshooting labs for **EVE-NG Community Edition**.

Zero servers, zero external libraries, and zero API calls—everything runs locally in your browser.

**Live App:** `https://<your-username>.github.io/enarsi-lab-studio/`

## Features

- **Environment Profile:** Configure your exact EVE-NG Cisco IOL Layer 3 and optional c7200 image/template names, IOS releases, and regex patterns for allowed physical and loopback interface names.
- **Lab Prompt Builder:**
  - **Practice Mode** (1 topic) and **Troubleshooting Mode** (up to 4 integrated topics) across 4 difficulty levels (**Easy**, **Medium**, **Hard**, **Expert**).
  - Covers 26 ENARSI topics across Routing Protocols, Layer 3 Features, VPN, Security, and Services, plus custom topics.
  - Generates randomized lab seeds and anti-repetition prompts (*Build a different lab with the same settings*).
- **17 Deterministic Mechanical Checks:** Paste the generated lab output to automatically validate the machine-readable block and IOS configs:
  1. Required blocks (`NODES`, `LINKS`, `LOOPBACKS`, `FAULTS`, `END`)
  2. IPv4 CIDR syntax (skips IPv6 entries safely)
  3. Network and broadcast address checks (`/31` permitted)
  4. Duplicate IPv4 address detection
  5. Overlapping link subnets and loopback/link overlaps
  6. Bidirectional link and subnet consistency
  7. Node reference validation
  8. Physical interface uniqueness & loopback separation
  9. Platform-specific interface regex validation
  10. Difficulty-appropriate node count (max 8)
  11. Graph connectivity check (BFS for isolated/disconnected routers)
  12. Fault count alignment
  13. Image profile consistency
  14. Fenced IOS config block & `configure terminal` presence
  15. Case-insensitive interface cross-check against configs
  16. IPv6 presence flag (marked as not mechanically checked)
  17. Suspicious addressing warnings (large P2P subnets or non-`/32` loopbacks)
- **Fix Prompt Generator:** Automatically compiles failed mechanical checks into a targeted correction prompt.
- **Offline SVG Topology Diagram:** Renders router nodes, deduplicated bidirectional links, curved parallel links, interface labels, and subnets directly from parsed `LINKS` data.
- **Answer-Leakage Warning:** Flags pasted labs containing `ROOT CAUSE` or `SOLUTION` text before saving or sharing.
- **Independent Cross-Check Workflow:** Builds blind reviewer prompts for a fresh chat and comparison prompts to reconcile findings with the original chat.
- **History, Attempts & Backups:** Tracks checked labs, manual EVE-NG deployment status, timed lab attempts, notes, light/dark mode, and full JSON export/import (Merge or Replace) backed by `localStorage`.

## Workflow

1. Set your **Environment Profile** (IOL / c7200 image names and interface patterns).
2. Choose **Mode**, **Difficulty**, and **Topic(s)**, then click **Build lab prompt**.
3. Paste the prompt into your AI chat (Pro/Thinking model recommended).
4. Paste the returned lab (without answers) into section 4 and click **Check lab** and **Draw topology**.
5. If any mechanical check fails, click **Build fix prompt** to regenerate cleanly.
6. Optionally run the **Independent Cross-Check** in a fresh chat, then boot the configs in EVE-NG and log your attempt in section 8.

## Usage

- **GitHub Pages:** Open the live URL on desktop or tablet—data saves automatically to browser `localStorage` on each device.
- **Fully Offline:** Download `index.html` and open it directly in any modern browser. Use **Export data** (JSON) in section 8 to move history and attempts between devices.

## Disclaimer

Mechanical checks validate syntax, addressing math, topology connectivity, and structural consistency only. Always boot and test configurations inside EVE-NG to confirm IOS command support and runtime behavior.
