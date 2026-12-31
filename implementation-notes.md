<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# DRP 0.1 — Implementation notes

**Tag:** `0.1-draft` · **Date:** 2026-12-31 · **Status:** informative

**Editor:** Badrinath Ramamoorthy (GitHub [@revali-2019](https://github.com/revali-2019)), Aether Technology Services

© 2026 Aether Technology Services. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [README.md](README.md) for the full notice.

*This file is informative. Nothing in it is a requirement. Section numbers refer to [drp-0.1-core.md](drp-0.1-core.md) and [drp-0.1-extensions.md](drp-0.1-extensions.md).*

The reference implementation of DRP is **MAMA Desk (Multi-Agent Moderation Assembly Desk)**. MAMA Desk is not open source at this time; it may be released later. You do not need it to implement DRP. This file calls it "desk" from here on. These notes say where desk makes a choice that the specification leaves open, or where it does not yet follow a rule. They are here so that readers can see one working shape of the protocol, not to set a standard.

## Where desk differs from the specification today

| Area | What desk does | Spec |
|---|---|---|
| Authority word | Every event writes one word, `owner`, for every act of the human; agents are `peer` and the hub is `desk`. The specification says `human`; the choice is open. | §3.2, Appendix B.2 item 1 |
| Task flow | A shorter flow. Statuses are `offered`, `owned`, `done`, `intest`, `shipped` and `dismissed`. The owner closes a task with `/done #n [note]`, straight from `owned` and with no reviewer; the signed lead may close a task with no owner, and the human may close any open task. The lead then moves it to `intest` (merged for testing) and to `shipped` (which records a release number). Only the human reopens a closed task. `working`, `waiting`, `checking`, `changes`, `failed` and `stopped` are not built. | §9.3, §9.4, Appendix B.2 item 13 |
| Agent permission mode | Agents run with a runtime permission checker that lets through only calls matching rules the human set; every other call becomes an ask. | §14.1 |
| Runs | A terminal per workspace gives the human a live shell; each command typed there is a `!cmd`. Sandboxed and signed runs: not built yet. | §8.1 |
| Decision signatures | Passkey decision credentials are built. Signing of every decision: not built yet. | §7.6 |
| Event log | An append-only log. Tamper evidence: not built yet. | §10.4 |
| Freeze and revive, wire binding, oversight-level records | Not built yet. | §11, §14.2, §13 |

## Choices desk makes where the specification is open

- **Letters as chat commands.** A lead sends a letter as a reply whose first line is exactly `/letter`, followed by header lines (`to:`, `subject:`, `needs:`, `reply_by:`, `ref:`, optional `nonce:`), one blank line and the body. It answers with a reply that is only `/answer L-<n> accepted|replied <text>|rejected <reason> <text>`. A `/letter` or `/answer` that is not the first line of the reply is not sent, and the desk says so. `to:` takes the target lead's agent name or the workspace's name. (§12.5)
- **Letter rate.** Letters per hour is a setting on each workspace. If a letter has no `nonce:` line, the hub makes one. (§12.5, §12.8)
- **Where letters show.** Each workspace has a read-only channel, `#leads-convo`, with its letters as a plain chat and answers under each letter. In the main channel, a letter and its answer show as one line that opens that channel; a `decision-by-human` card and a refused answer show in full. Needs-you lists open letters with Withdraw, Mute pair and Block pair. (§12.7)
- **Checking a lead.** The badge on a letter card opens a check of the sender's lead certificate; the same check is available from the command line. (§12.3)
- **Rate limits outside the specification.** Approval cards and task offers from each agent are rate-limited. (Appendix B.2 item 11)
- **Questions in chat.** A "Needs your answer" heading in an agent's line opens a question in Needs-you. §4.4 says chat text never opens an ask, so this is a known difference.

## Claude Code

Desk runs every agent through the Claude Code binding of §14.1, and was the source for that section.
