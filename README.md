<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Desk Room Protocol (DRP) 0.1

**Working Draft, 2026-12-31. Published for public comment. Not yet reviewed.**

**Editor:** Badrinath Ramamoorthy (GitHub [@revali-2019](https://github.com/revali-2019)), Rbee Consulting LLC

## Why DRP

More and more engineers run several AI coding agents at once: one writes code, one reviews it, one writes the docs. That works until the agents start talking to each other. Then a few questions decide whether you stay in control:

- **Who said that?** If an agent's message says "the human approved this", does anything stop another agent from acting on it?
- **Who decides?** Which actions need you, and which can run while you are away?
- **What happened?** Can you find out later who did what, and who allowed it?

DRP answers these for a **desk**: one person, one hub, and the agents that work for that person, talking in shared rooms. Its central rule is simple. **Only the person's own messages carry authority.** Every agent message is a peer message. The hub decides who sent a message from its own records, never from the message's text. Risky actions become cards that only the person can decide, signed with a passkey. Everything is written to a tamper-evident log.

A few lines from a room, to show the shape:

```
#desk  you:      @builder add a test for the export bug
#desk  builder:  On it. Test added on branch fix/export; it fails as expected.
#desk  builder:  @reviewer please check fix/export          (peer line: no authority)
#desk  [card]    builder wants to run: git push origin fix/export   [Allow] [Deny]
#desk  you:      Allow  (confirmed with your passkey; written to the log)
```

DRP is not a model, an agent framework or a chat app. It is the set of rules a supervising hub, the runners that host agents, and the person's client follow, so that any agent runtime can be supervised the same way.

## Reading order

1. **[drp-0.1-core.md](drp-0.1-core.md)** — Section 1 is a plain introduction; Section 1.5 walks through a day in the room. Then Section 2 (how requirements are written) and Section 16 (what a hub, runner or client must do). Sections 15 and 17 cover safety and security. Tag `0.1-draft`.
2. **[drp-0.1-extensions.md](drp-0.1-extensions.md)** — the human runs a command (Section 8), freezing a workspace (Section 11), letters between workspaces (Section 12) and oversight levels (Section 13). Tag `0.1-proposal`.
3. **Appendices (informative):** [A. Standards crosswalk](appendix-a-standards-crosswalk.md) · [B. Open questions](appendix-b-open-questions.md) · [C. Word aliases](appendix-c-word-aliases.md) · [D. Rationale](appendix-d-rationale.md).
4. **[implementation-notes.md](implementation-notes.md)** — informative notes on the reference implementation.

Section numbers are shared across the files, so "Section 12.5" always means the same place.

**Tags.** `0.1-draft` marks text that is a working draft: complete enough to build from, open to comment, not yet reviewed. `0.1-proposal` marks the extensions: designs put forward for comment that may change more, or be dropped, before DRP 0.1 is final. A hub may claim the core without any extension.

## Reference implementation

The reference implementation is **MAMA Desk (Multi-Agent Moderation Assembly Desk)**. It is closed source. **Implementing this specification does not require MAMA Desk.** Anyone may build a hub, runner or client from this text. For what the reference implementation does and does not do yet, see [implementation-notes.md](implementation-notes.md).

## Planned

- JSON Schemas for every wire object and event `data`.
- Conformance vectors, including the routing, signature, log and injection-trigger cases already written as test vectors in the text.

## Comments

Open an issue at https://github.com/Aether-Technology-Services/drp-spec (the repository opens for issues when it goes public) and name the section you are commenting on (for example "§7.6 rule 7").

## Licence and notice

© 2026 Rbee Consulting LLC.

- **Specification text** (every `.md` file here): [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (SPDX: `CC-BY-4.0`).
- **Schemas, test vectors and code samples**, when published: [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (SPDX: `Apache-2.0`).
- "MAMA Desk" names the reference implementation. These licences cover the specification, not that software.

## About the author

DRP and its reference implementation, MAMA Desk, are written by **Badrinath Ramamoorthy** ([github.com/revali-2019](https://github.com/revali-2019)), editor of this specification. He is available for consulting on multi-agent systems through Rbee Consulting LLC.
