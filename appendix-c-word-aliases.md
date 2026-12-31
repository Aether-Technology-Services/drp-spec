<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# DRP 0.1 — Appendix C. Word aliases

**Tag:** `0.1-draft` · **Date:** 2026-12-31 · **Status:** Working Draft, not yet reviewed

**Editor:** Badrinath Ramamoorthy (GitHub [@revali-2019](https://github.com/revali-2019)), Aether Technology Services

© 2026 Aether Technology Services. The text of this specification is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [README.md](README.md) for the full notice.

Section numbers are shared across the DRP 0.1 files: Sections 8, 11, 12 and 13 are in [drp-0.1-extensions.md](drp-0.1-extensions.md); every other section is in [drp-0.1-core.md](drp-0.1-core.md); the appendices are separate files.

*This appendix is informative.*

---


Older words for the same state. A hub SHOULD write the wire value, and MUST still accept every listed alias on read.

| Thing | Aliases accepted on read | Wire value |
|---|---|---|
| Agent running a turn | `busy`, `work` | `working` |
| Agent on an open ask | `waiting-permission`, `wait` | `waiting` |
| Agent not running | `off` | `stopped` (a productivity sample `off` means the desk itself was down) |
| Helper finished | `done` | `completed` |
| Artifact sent back | "Denied" (a display label) | `changes` |
| Ask decision from "Always allow…" | `always-allow` | `allow` |
| "held" | held by the loop guard; `held for reload` | both stay; no task state uses "held" (but see letter state `held`, [Section 12.6](drp-0.1-extensions.md#126-handshake)) |
| Ask closed with no answer | `timed out` | `timed-out` |
