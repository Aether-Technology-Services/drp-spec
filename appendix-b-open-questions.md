<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# DRP 0.1 — Appendix B. Open questions (informative)

**Tag:** `0.1-draft` · **Date:** 2026-12-31 · **Status:** Working Draft, not yet reviewed

**Editor:** Badrinath Ramamoorthy (GitHub [@revali-2019](https://github.com/revali-2019)), Aether Technology Services

© 2026 Aether Technology Services. The text of this specification is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [README.md](README.md) for the full notice.

Section numbers are shared across the DRP 0.1 files: Sections 8, 11, 12 and 13 are in [drp-0.1-extensions.md](drp-0.1-extensions.md); every other section is in [drp-0.1-core.md](drp-0.1-core.md); the appendices are separate files.

*This appendix is informative.*

---


None of these questions blocks DRP 0.1. B.1 lists values and defaults chosen in this draft that still need confirming. B.2 lists questions that need a design decision; they are deferred to DRP 0.2. Comments on either list are welcome.

### B.1 Defaults to confirm

1. Budget numbers: 8 per confirmed task, 24 room cap, 60 minutes before an absent reviewer passes to the human. Right?
2. Capture ("Make this a task?"): on by default, or turned on per workspace?
3. The `5min` grant cap of 20 calls, and the escalation sizes (400 lines, 25 files, 3 retries in 10 minutes). Right?
4. Should the daily docs-merge grant be offered automatically each morning, or only when an agent asks for it?
5. Should moving an action down to level C need a second confirm, as a run card does for a command it cannot verify?
6. Should level-C events show in the room (a quiet count per agent), or only in the log?
7. Log and pairing defaults: 180-day minimum log retention with a 30-day floor (10.4); a Merkle tree beside the hash chain rather than per-workspace chains (10.4); physical presence for the first pairing as an OS-verified console prompt (12.2); lead certificates valid 90 days by default, 365 at most (12.3). Right?
8. Signing defaults: `deny` and revokes signed at SHOULD, not MUST (7.6); synced passkeys at SHOULD NOT for level A rather than MUST NOT (7.6); every allow signed, even on level-B and level-C asks (7.6); `allow-5min` as a grant over the scope the card shows (7.7). Right?
9. Letter defaults: 20 letters per hour per pair unless the sending workspace sets another value from 1 to 100, 2 open `needs: reply` letters and 1 open `decision-by-human` letter per pair (12.8). Right?

### B.2 Open for 0.2

Each of these needs a design decision. This draft keeps the text as it stands and does not block on them.

1. **The word "owner".** Today it names the owner of a task (a human or an agent) and the agent a branch or worktree belongs to. Proposal: "the human" is the only term for the person who runs the desk; "owner" is always "owner of X"; the `authority` value for the human is `human` ([Section 3.2](drp-0.1-core.md#32-sender-and-authority)). Another option is one word, `owner`, for every act of the human. [Section 3.2](drp-0.1-core.md#32-sender-and-authority) says `human` until this question is settled.
2. **"held" has a third meaning.** It already means held by the loop guard and held for reload; letters add the state `held` ([Section 12.6](drp-0.1-extensions.md#126-handshake)). Consider another word.
3. **Grant "scope" and lifetime.** [Section 7.2](drp-0.1-core.md#72-grants) uses scope for the lifetime (`5min`, `session`); [Section 13.4](drp-0.1-extensions.md#134-grants-level-b) uses scope for agent, tool and folder, with the lifetime in `ttl`. One vocabulary is needed.
4. **Grant end vocabulary.** Statuses `active`, `ended` and `removed` ([Section 7.2](drp-0.1-core.md#72-grants)), end reasons ([Section 19.5](drp-0.1-core.md#195-grant-end-reasons-section-134)), and a `grant.revoked` event that every runner obeys ([Appendix A.2](appendix-a-standards-crosswalk.md#a2-gaps-against-these-frameworks) item 1) should become one set.
5. **Freeze and `day` grants.** [Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace) ends session and 5-minute grants on a freeze; only [Section 13.4](drp-0.1-extensions.md#134-grants-level-b) says `day` grants end too.
6. **Release card.** Whether the "Release &lt;sha&gt;?" ask ([Section 7.4](drp-0.1-core.md#74-the-release-pointer)) and a level-A release card ([Section 13.3](drp-0.1-extensions.md#133-fixed-a-actions-that-never-leave-level-a)) are the same card.
7. **Minimum timeouts.** Whether DRP sets a minimum for the permission and ask timeouts ([Section 7.1](drp-0.1-core.md#71-asks)).
8. **Receipts.** Whether `held` belongs on every receipt ([Section 4.3](drp-0.1-core.md#43-receipt)).
9. **Event `data` schemas.** [Section 19.1](drp-0.1-core.md#191-event-types) names the event types and the sections give their fields as tables, but there is no machine-readable JSON Schema per type yet.
10. **Endpoints not yet at field-table level.** Artifact, level-move and credential endpoints are named in [Section 14.2](drp-0.1-core.md#142-http-and-json-wire-binding) but not specified.
11. **Limits and modes.** Rate limits on asks, tasks, cards and bytes; a "human away" mode; marking fixed-A cards differently; recording decision latency.
12. **Crosswalk gaps.** Identity mapped to OAuth or workload identity, signed agent-to-agent messages, and conformance fixtures with prompt-injection cases ([Appendix A.2](appendix-a-standards-crosswalk.md#a2-gaps-against-these-frameworks)).
13. **Release states and closing without review.** [Section 9.4](drp-0.1-core.md#94-moves) requires every task to be checked before `done` and has no release states. Should DRP add states after `done` for merge and release, and should a workspace be able to opt out of review for some tasks?
