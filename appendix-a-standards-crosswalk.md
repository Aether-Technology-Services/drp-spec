<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# DRP 0.1 — Appendix A. Standards crosswalk (informative)

**Tag:** `0.1-draft` · **Date:** 2026-12-31 · **Status:** Working Draft, not yet reviewed

**Editor:** Badrinath Ramamoorthy (GitHub [@revali-2019](https://github.com/revali-2019)), Aether Technology Services

© 2026 Aether Technology Services. The text of this specification is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [README.md](README.md) for the full notice.

Section numbers are shared across the DRP 0.1 files: Sections 8, 11, 12 and 13 are in [drp-0.1-extensions.md](drp-0.1-extensions.md); every other section is in [drp-0.1-core.md](drp-0.1-core.md); the appendices are separate files.

*This appendix is informative.*

---


> **DRAFT.** Some of the frameworks below are still drafts or are changing, and this table has not been checked against their final texts. Dates when duties take effect are left out until they are checked.

No rule checked binds a coding-agent supervision protocol by itself. This appendix shows where DRP lines up with frameworks a reviewer may know. It describes alignment, not compliance: DRP specifies mechanisms, and a deployment's compliance depends on its organisation and use. Most desks that supervise coding agents are unlikely to be high-risk systems under the EU AI Act; the Act is listed here as a benchmark.

### A.1 Alignment

| Standard | Provisions | DRP mechanisms |
|---|---|---|
| NIST AI RMF 1.0 | GOVERN, MAP, MANAGE; MANAGE 2.4 (disengage or deactivate) | Human-only authority (3, 15); oversight levels (13); event log (10); stop and revoke (A.2 item 1) |
| NIST SP 800-53 Rev. 5 | AC (access control; AC-6 least privilege), AU (audit; AU-9, AU-10, AU-11), IA (identification and authentication), CM (configuration management) | Token checks (3); grants with scope, ttl and cap (13.4); event log (10); release pointer (7.4) |
| EU AI Act, Regulation (EU) 2024/1689 | Art. 12 (record-keeping), Art. 14 (human oversight; 14(4)(e) stop), Art. 26 (deployer duties, log retention) | Event log (10); asks and levels (7.1, 13); stop moves (9.4) |
| OWASP Top 10 for Agentic Applications 2026 | ASI03, ASI07, ASI09 | Grants and verdicts (13.4, 13.6); letters and peer authority (12, 3) |

### A.2 Gaps against these frameworks

1. A stop and revoke event (`halt`, `grant.revoked`) that every runner obeys (EU Art. 14(4)(e), RMF MANAGE 2.4).
2. Tamper-evident record keeping, met by [Section 10.4](drp-0.1-core.md#104-tamper-evident-log) (hash chain, signed checkpoints, 180-day default retention). Deployers subject to EU Art. 26 should check that the retention they set meets their own duty (SP 800-53 AU-9/10/11).
3. Identity mapped to OAuth or workload identity, and signed agent-to-agent messages (OWASP ASI07).
4. Conformance test fixtures, including prompt-injection and hijack cases.
