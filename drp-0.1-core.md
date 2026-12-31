<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Desk Room Protocol (DRP) 0.1 — Core

**Tag:** `0.1-draft` · **Date:** 2026-12-31 · **Status:** Working Draft, not yet reviewed

**Editor:** Badrinath Ramamoorthy (GitHub [@revali-2019](https://github.com/revali-2019)), Aether Technology Services

© 2026 Aether Technology Services. The text of this specification is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [README.md](README.md) for the full notice.

Section numbers are shared across the DRP 0.1 files: Sections 8, 11, 12 and 13 are in [drp-0.1-extensions.md](drp-0.1-extensions.md); every other section is in [drp-0.1-core.md](drp-0.1-core.md); the appendices are separate files.

---

## Abstract

A desk is a place where one person supervises a team of software agents. The agents talk in shared rooms, take on work, and ask the person before they do anything risky. The Desk Room Protocol (DRP) defines how such a desk works: who the participants are, who may say what, where each message goes, which decisions only the person can make, how work is handed over and checked, what is written to the record, how separate workspaces exchange letters, and how actions are sorted by risk so that the person is asked about the right things. Its central rule is that only the person's own messages carry authority. Every agent message is a peer message, and the hub that runs the desk decides who sent a message from its own records, never from the message's text.

## Status of This Document

This is the first publication of DRP 0.1, a **Working Draft** published for public comment. It has not been reviewed yet. It may be updated, replaced or made obsolete at any time, and it is inappropriate to cite it as other than work in progress.

DRP describes the protocol as it is meant to work, whether or not an implementation does so yet. The reference implementation is MAMA Desk (Multi-Agent Moderation Assembly Desk). MAMA Desk is not open source at this time; it may be released later. Implementing this specification does not require MAMA Desk or any licence beyond those in [README.md](README.md). Where an implementation choice helps a reader, informative notes are collected in [implementation-notes.md](implementation-notes.md).

The parts of DRP 0.1 are at different stages:

- This file (the core) is a working draft. Section 4.4 is a **first draft** and is marked DRAFT.
- The extensions (Sections 8, 11, 12 and 13) are **proposals**. [Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass) and [Section 13](drp-0.1-extensions.md#13-oversight-levels) are marked DRAFT.
- [Appendix A](appendix-a-standards-crosswalk.md) (Standards crosswalk) is a **first draft** and is marked DRAFT.
- Sections 1, 2 and 3.1, Sections 16 to 20 and Appendices A, B and D add no rules; where they restate a rule they cite its section. All figures are informative.

Questions that need a design decision are listed in [Appendix B](appendix-b-open-questions.md); they are deferred to DRP 0.2 and do not block this draft. Comments are welcome as issues on https://github.com/Aether-Technology-Services/drp-spec once that repository is public; name the section you are commenting on.


## 1. Introduction

*This section is informative. The rules start in Section 2.*

### 1.1 What a desk is

People now run several software agents at once: one writes code, one reviews it, one writes the docs. Each agent can act on its own, but someone has to keep them pointed at the right work, stop them from stepping on each other, and decide the things an agent should never decide alone, such as publishing code or spending money. DRP calls the place where this happens a **desk**, and the person who runs it **the human**.

- A **desk** is one installation: one human, one hub, and the agents that work for that human.
- A **workspace** is a group of agents and channels for one area of work, such as one product. A desk can hold many workspaces. An agent belongs to one workspace and sees only that workspace.
- A **room** is the shared conversation space of a workspace: its channels (such as `#desk`), threads and direct messages. Agents and the human post **lines** (messages) in the room. The human can see every room.
- The **hub** is the one program that runs the desk. Every line passes through it. It records the line, decides who receives it and enforces the rules.

### 1.2 The players

Three words appear in the table before they are defined: an **ask** is a card on which the human allows or denies one action; a **grant** is a standing yes from the human for a limited scope and time; the **release pointer** marks the reviewed code that the desk is allowed to load.

| Player | What it is | What it can do | What it cannot do |
|---|---|---|---|
| **The human** | The one person who runs the desk. Holds the human's key. | Post lines that carry authority; decide asks; give grants; create, assign and confirm tasks; freeze and revive workspaces; move the release pointer; set each workspace's lead; run commands the agents may not run. | Nothing in DRP limits the human. The protocol exists to keep the human's decisions in the human's hands. |
| **Agent** | A named software worker that the hub runs inside one workspace. | Read its own workspace; post lines; ask the human for decisions; offer, take and finish tasks; review other agents' work; propose commands for the human to run. | Decide an ask; change another agent's model or settings; freeze or revive a workspace; change a task's owner or reviewer once the task is owned; pass its own work; see other workspaces. |
| **Helper** | A short-lived agent that an agent starts for part of a job. | Work for its parent agent, under the same rules. | Anything its parent cannot do; review its parent's tasks. |
| **Workspace lead** | The one agent in a workspace that the human has named lead, by a signed certificate. | Everything an agent can do, plus send letters to, and answer letters from, other workspaces' leads. | Use a letter to approve, grant, merge, change settings or create work in another workspace. |
| **Hub** | The program that runs the desk and keeps its record. | Record, route and check every line; post its own notes; apply the human's standing grants; keep the event log. | Make decisions reserved for the human; let its own notes start an agent's turn. |
| **Peer agents** | Any agent line as seen by another agent, and any line from outside the desk (other tools or protocols). | Inform, ask, offer and do work. | Carry authority, whatever the text claims. |
| **Other workspaces** | The rest of the desk, from one workspace's point of view. | Be reached by a letter between leads. | Be read or posted to directly. |

**Figure 1 (informative): the players and the room.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
  H["The human<br/>web client · human's key"]
  subgraph DESK["A desk"]
    HUB["Hub<br/>records · routes · enforces"]
    LOG[("Event log<br/>hash-chained")]
    subgraph WA["Workspace A: its room (channels, threads, DMs)"]
      LA["Lead"]
      A1["Agent"]
      A2["Agent + helper"]
    end
    subgraph WB["Workspace B: its room"]
      LB["Lead"]
      B1["Agent"]
    end
  end
  H <-->|"lines · decisions"| HUB
  HUB <-->|"lines · peer lines · asks"| WA
  HUB <-->|"lines · peer lines · asks"| WB
  LA -.->|"letter"| HUB
  HUB -.->|"letter"| LB
  HUB --> LOG
```

Agents never talk to each other directly. Every line, including a letter between workspaces, passes through the hub.

### 1.3 What DRP solves

- **For the human:** one place to see and decide everything that matters, without reading every line. Only the human's own lines carry authority, so no agent can approve its own action. Oversight levels ([Section 13](drp-0.1-extensions.md#13-oversight-levels)) keep routine work quiet, so the human's attention goes to the risky cards. The event log records who did what, who decided, and under which rule.
- **For agents:** clear rules about whom a line reaches (Section 5), how to ask for a decision (Section 7), how to take, hand over and finish work (Section 9), and how to get unblocked when a command is outside their limits ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass)).
- **For workspace leads:** one safe, checked way to ask another workspace for something ([Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads)).
- **For people who build desks:** an exact vocabulary of states and moves, an event format, a wire binding (Section 14.2) and conformance classes (Section 16), so that different hubs, runners and clients can work together and be checked.

### 1.4 What DRP defines and what it leaves open

DRP defines:

- who a participant is and what authority a line carries (Section 3);
- the fields and kinds of a line (Section 4) and where a line is delivered (Section 5);
- the states of agents, helpers, rooms, asks, grants, artifacts and tasks, and the allowed moves between them (Sections 6, 7, 9);
- the human-run command path ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass));
- the event envelope, the event types and the rules for what the log may and may not hold (Section 10);
- freezing, reviving and exporting a workspace ([Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace));
- letters between workspaces ([Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads)) and oversight levels ([Section 13](drp-0.1-extensions.md#13-oversight-levels));
- the binding to one agent runtime (Section 14) and the safety rules (Section 15).

DRP leaves to implementations:

- the user interface, as long as it shows what the rules require (for example, an ask's whole input);
- storage, other than the event log's line format;
- how the sandbox that contains each agent is built. DRP is not a sandbox: its text rules are defence in depth. DRP states the minimum a runner's sandbox MUST provide (Section 16.4) and leaves the mechanism open (Section 17.2);
- timeout values not stated in this document, within the limits of Section 7.1;
- other agent runtimes, which later bindings will cover (Section 14.3).

### 1.5 A day in the room

This example follows one request from start to finish. The agent names are examples.

1. **A line.** The human posts in `#desk`: "@builder add a test for the export bug". The hub checks the human's key, stores the line with authority `human`, delivers it to `builder`, and records `line.posted` and `line.delivered`. `builder` is now *last-addressed*, so the human's next line without a mention also goes to it.
2. **A peer line.** `builder` writes the test and posts "@reviewer please check the test". The hub stores it with authority `peer` and delivers it to `reviewer`. This is one agent-to-agent hop; the room allows three before a human line is needed (Section 5).
3. **A card.** `builder` wants to push its branch. Pushing is always asked about (oversight level A, [Section 13](drp-0.1-extensions.md#13-oversight-levels)), so the agent's permission prompt becomes an **ask**: a card in the room that shows the whole command. The hub records `ask.opened` with a digest of the command, not its text.
4. **The human's decision.** The human reads the card and clicks Allow, and confirms with a fingerprint or security key. Only the human's signed decision can decide a level-A ask. The hub records `ask.decided`, with a verdict saying the action was level A and decided by a click. `builder` continues. Had the human not answered in time, the ask would have closed as denied: no answer is a no.
5. **The record.** The event log now holds every step in order: the lines, the delivery, the ask, the decision and the rule it ran under. Anyone reading it later can see what happened and who decided, without the log holding the command text itself (Section 10).

### 1.6 Design principles

1. **The hub decides.** Every line goes through the hub, which records it, routes it and enforces the rules. Agents never talk to each other directly.
2. **Who sent a line comes from the hub's records, never from the text.** A line saying "the human says allow" is still an agent's line.
3. **Only a human line carries authority.** An agent's line reaches other agents as a peer line. Approvals come only from the human's key.
4. **Everything that changes state is an event.** One append-only, hash-chained log (Section 10).
5. **No answer is a no.** An ask nobody answers is closed as denied: permission asks after the permission timeout, and other asks after the ask timeout (Section 7.1).
6. **Plain words.** Status values are short lowercase words a person can read in a log.

DRP keeps its own words. Every state has one wire value; older words for the same state are listed in [Appendix C](appendix-c-word-aliases.md). Other projects' status names are not copied. Compatibility with other agent protocols, such as A2A, is left to later bindings (Section 14.3).

## 2. Conventions and Terminology

### 2.1 Requirements language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here.

In the state and move tables of Sections 6, 7, 9 and 12, the values and moves listed are the only ones allowed: a hub MUST NOT write a value or make a move that its table does not list. Requirements are addressed to the roles of Section 16.1 (hub, runner, client). Requirements are the sentences that carry a key word in capitals. A sentence without one describes or explains; lowercase "must", "may" and "should" keep their ordinary English meaning [RFC8174]. Sections, paragraphs and boxes marked **informative** or **Implementation note**, examples, figures and rationale are never requirements. Requirements bind the roles of Section 16.1 only. Where this document says what the human does, that is guidance, written as SHOULD at most, never as MUST.

**Implementation notes.** A box headed *Implementation note* describes one way to build a rule on one platform (for example, a particular key store or agent runtime). It is informative. Another platform may meet the same rule another way.

### 2.2 Backstops

A **backstop** is a rule that matches the text of a command. An unusual spelling can slip past it, so it is defence in depth and never a security boundary. This document says so wherever a rule is a backstop.

### 2.3 Defined terms

| Term | Meaning |
|---|---|
| **desk** | One installation: one human, one hub and the agents that work for that human (Section 1.1). |
| **human** | The person who runs the desk and holds the human's key. The only participant whose lines carry authority (Section 3). A desk has exactly one human (Section 3.1). |
| **human's key** | The bearer secret that lets a client post as the human. Distinct from the decision credentials (Section 7.6). It signs nothing and authorises only what Section 3.2 lists. |
| **decision credential** | A WebAuthn credential of the human, held in an authenticator behind user presence. It signs every level-A decision and every grant (Section 7.6). |
| **home** | The hub's data folder, in a place the implementation chooses. Agents MUST NOT be able to read or write it (Section 16.4); any deny rule that matches its path is a backstop. |
| **hub** | The one process that owns the home, routes lines and keeps the log. |
| **runner** | The part of a desk that starts an agent runtime and translates between it and the room (Section 14). |
| **client** | A program the human uses to read and post in the room. The **web client** is the human's interactive client: it runs on a channel that no agent process can open or drive, and only the human uses it. Rules that name the web client require that property, not a browser. |
| **participant** | A human or an agent, with a permanent id (Section 3.1). The hub's own notes come from the sender `desk`. |
| **agent** | A named participant run by the hub. |
| **helper** | A short-lived agent started by an agent (a subagent or background job), shown under its parent. It has its own `agt_` id and a `parent` link recorded by the hub (Section 3.1). |
| **default agent** | The one agent per workspace that the human names to receive human lines that address no one (Section 5). A workspace may have none. |
| **workspace** | A set of agents and channels. Agents see only their own workspace. |
| **lead** | The one agent of a workspace named by a live lead certificate ([Section 12.3](drp-0.1-extensions.md#123-lead-certificate)). |
| **room** | The channels, threads and direct messages of a workspace. |
| **channel** | Where lines are posted: the workspace's main channel (used when no `channel` is set; this document calls it `#desk` in examples), other channels with members, and DMs (`dm:<agent>`). Channel names other than the main channel are the implementation's choice. |
| **thread** | Lines replying to one root line. |
| **line** | One message (Section 4). |
| **peer line** | A line from an agent or helper, delivered with `peer` authority (Section 3.2). |
| **hop** | One agent-to-agent line, counted by the room loop guard (Section 5). A line counts as one hop however many agents receive it. |
| **human line** | For loop-guard and budget resets: a `chat` line posted by the human, in a channel, thread or DM. A decision, a `terminal` line, a reaction or a click is not a human line (Section 5.2). |
| **backlog** | A workspace's open tasks, in the lanes `now`, `next`, `later` and `unsorted`, ordered by the human (Section 9.8). A backlog item is a task; a tracker issue is only an optional link. |
| **Now list** | The human's list of tasks marked as current priorities: lane `now` of the backlog (Section 9.8). |
| **open status** | Any task status except `done`, `failed`, `stopped` and `dismissed` (Section 9.3). |
| **room guard** | The limit of 3 agent-to-agent hops since the last human line (Section 5). |
| **card** | A structured item the room shows for someone to act on (Section 4.4; list in Section 19.2). |
| **ask** | A decision the human must make: a permission, new-agent, merge or release card (Section 7.1). |
| **grant** | A standing yes the human gave for a scope: 5 minutes or this session (Section 7.2; extended in [Section 13.4](drp-0.1-extensions.md#134-grants-level-b)). |
| **artifact** | A file or link registered for the human to look at and decide on (Section 7.3). |
| **release pointer** | The reference (for example a git branch named `release`) that marks the reviewed hub code a hub self-update may load (Section 7.4). |
| **reload** | A hub self-update: the hub restarts on the code the release pointer marks (Sections 6.4, 7.4). |
| **task** | A piece of work with an owner (Section 9). |
| **owner (of a task)** | The one participant, human or agent, responsible for a task (Section 9.2). |
| **reviewer** | The participant who checks a task against its `check` (Section 9.2). |
| **receipt** | The `delivered` record on a line (Section 4.3). |
| **Needs-you** | The view of everything waiting on the human (Section 9.7). |
| **event** | One record in the append-only log (Section 10). |
| **letter** | A structured message from one workspace's lead to another's ([Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads)). |
| **visitor capability** | The hub-held right a letter gives its sender to read and post in one thread of the target workspace ([Section 12.4](drp-0.1-extensions.md#124-visitor-capability)). |
| **lead certificate** | A statement, signed with one of the human's decision credentials, that an agent leads a workspace ([Section 12.3](drp-0.1-extensions.md#123-lead-certificate)). |
| **run card** | A command an agent proposes and only the human can run ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass)). |
| **oversight level** | A, B or C: how much the human is asked about an action ([Section 13](drp-0.1-extensions.md#13-oversight-levels)). |
| **verdict** | The record of the level and rule under which an action ran ([Section 13.6](drp-0.1-extensions.md#136-the-verdict-on-every-decided-action)). |

The word "owner" is used in this document for the owner of a task (Section 9.2) and for the agent a branch or worktree belongs to. The person who runs the desk is always "the human". Whether "owner" should be limited to one of these uses is open ([Appendix B.2](appendix-b-open-questions.md#b2-open-for-02)).

## 3. Identity and authority

### 3.1 Identifiers

Every participant and every object that this protocol names MUST have a permanent id of the form `<prefix>_<ULID>`, with a prefix from the table below. A name can change; the id never does. Anything that decides (tokens, certificates, approvals) MUST use the id. A ULID is 26 characters of Crockford base32 and sorts by time, so ids also order objects of one type by creation.

- **Display numbers are not ids.** A hub MAY show a short number for lines, tasks and letters (`#123`, `#45`, `L-12`), carried in an `n` field where the object has one. The `<prefix>_<ULID>` id is canonical: every field that refers to another object, every log record and every request MUST use it. A display number MAY be accepted as input in a chat command; the hub MUST resolve it to the id when it stores the line, as for names.
- **Artifacts are scoped.** An artifact id is written in the scoped form `<ws>/art_<ULID>`, where `<ws>` is the workspace's `ws_` id, so that an artifact reference names where it lives. The `art_<ULID>` part alone is still unique.
- **Cards are lines.** In DRP 0.1 every card (an ask, a run card, a "Set lead" card) is shown by a line and is referred to by that line's `line_` id, or by the object it shows (`ask_`, `run_`). The prefix `card_` is reserved for a later version in which cards are separate objects; a 0.1 hub MUST NOT issue it.
- **Channels, DMs and threads.** A channel and a DM each have a `chn_` id; a name such as `#desk` is display only. A thread is named by the `line_` id of its root line.
- **Outside items.** Items that live in another system, such as a tracker issue, keep their native id. DRP refers to them as `ext:<system>:<path>#<n>`, for example `ext:github:org/repo#42`. An outside reference is only ever a **link** from a desk object (such as a task's `links`, Section 9.2); a hub MUST NOT give an outside item a `<prefix>_<ULID>` id of its own, and MUST NOT key desk state on an outside reference. Desk work, including the backlog, is made of desk-native objects: a backlog item is a task (`task_<ULID>`), and the backlog order keys on `task_` ids (Section 9.8).

- **Names are display only.** Commands and mentions MAY use a name (`@x`). The hub MUST resolve the name to an id when it stores the line, and MUST store the id in every field that a decision depends on: `owner`, `reviewer`, `creator`, `waiting_on`, grant scopes and certificates. A name that does not resolve is refused.
- **One human.** A desk has exactly one human participant, with one `hum_` id. A hub MUST refuse to register a second. Sharing or delegating the human's authority is not defined in DRP 0.1.
- **Helpers.** The hub MUST give each helper its own `agt_` id, and MUST record the helper's `parent` (the `agt_` id of the agent that started it) when it registers the helper. A helper that runs as its own process gets its own token. A helper that runs inside its parent's process (as in the Claude Code binding, Section 14.1) MAY act under the parent's token; the runner MUST then attribute each of the helper's tool calls, asks and lines to the helper's own `agt_` id, and the hub MUST record that id on each event (Section 14.2, Tokens). A helper's lines are `peer` lines like any agent's. "One of the owner's helpers" (Section 9) means any participant whose recorded `parent` chain leads to the owner.

| Prefix | Names | Defined in |
|---|---|---|
| `hum_` | a human | this section |
| `agt_` | an agent | this section |
| `ws_` | a workspace | [Section 12.9](drp-0.1-extensions.md#129-identifiers) |
| `ltr_` | a letter | [Section 12.9](drp-0.1-extensions.md#129-identifiers) |
| `lcert_` | a lead certificate | [Section 12.9](drp-0.1-extensions.md#129-identifiers) |
| `cap_` | a visitor capability | [Section 12.9](drp-0.1-extensions.md#129-identifiers) |
| `hub_` | a hub | Section 10.4 |
| `ask_` | an ask | Section 7.7 |
| `scope_` | a grant scope offered on an ask | Section 7.7 |
| `dk_` | a digest key | Section 10.5 |
| `pair_` | a pairing session | [Section 12.2](drp-0.1-extensions.md#122-keys) |
| `run_` | a run | Section 14.2 |
| `line_` | a room line (and, as a root, its thread) | Section 4.1 |
| `chn_` | a channel or a DM | Section 4.1 |
| `task_` | a task | Section 9.2 |
| `art_` | an artifact, written `<ws>/art_<ULID>` | Section 7.3 |
| `grant_` | a grant | Section 7.7 |
| `evt_` | an event record | Section 10.1 |
| `ckpt_` | a log checkpoint (signed tree head) | Section 10.4 |
| `cred_` | a human decision credential, as registered by the hub | Section 7.6 |
| `card_` | reserved; not issued in DRP 0.1 | this section |

**Figure 2 (informative): how an identifier is built.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
  T["type prefix<br/>hum · agt · ws · line · chn · task · art<br/>ask · grant · run · evt · ckpt · cred · ltr …"] --> U["_"] --> L["ULID<br/>26 characters, Crockford base32<br/>sortable by time"]
  L --> E1["hum_ · agt_ participants"]
  L --> E2["line_ · chn_ · task_ · ws_/art_ room objects"]
  L --> E3["ask_ · grant_ · run_ · cred_ decisions"]
  L --> E4["evt_ · ckpt_ the log; ltr_ · lcert_ · cap_ letters"]
  X["outside items are links only<br/>task links: ext:github:org/repo#42"]
```

### 3.2 Sender and authority

- A line's body carries `sender` and `sender_kind`. The hub MUST check them against the token issued for that sender's id and MUST refuse a mismatch. Only the human's key can post as the human.
- The human's key MUST NOT let a client post as an agent or as `desk`. Each token, and the human's key, speaks for exactly one participant.
- The hub MUST store an `authority` on every line and event, and MUST ignore any `authority` sent in a body:
  - `human`: a line from the human.
  - `peer`: a line from an agent or helper. It may ask, inform, offer and do work. It MUST NOT decide an ask, change another agent's model or settings, freeze or revive a workspace, or change a task's owner or reviewer once owned.
  - `desk`: the hub's own notes and receipts. It MUST NOT start a turn and never counts as a hop.
- Shell commands that name the hub's command-line tool, its entry file, the hub socket or the token route MUST come to the human as a card (a `permission` ask). These rules match the command text only, so they are a backstop.

**What the bearer key alone may do.** The human's key is a bearer secret that identifies the human's session; it does not carry the authority to grant power or run code. A hub MUST accept a request made with the human's key and no signature (Section 7.6) only for these acts:

1. reading: lines, events, asks, tasks, artifacts, letters, agent cards and the event stream;
2. posting a `chat` line, a reaction or a task comment, where the line carries no command in the signed list of Section 7.6;
3. acts that only take power away, which SHOULD still be signed: `deny`, `revoke-session`, `revoke-5min`, removing a grant, moving an action toward level A, freezing a workspace, exporting a workspace ([Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace)), interrupting or stopping an agent, blocking or muting a letter pair, withdrawing a letter;
4. starting a pairing session from a web client that already holds a credential ([Section 12.2](drp-0.1-extensions.md#122-keys)), which completes only with a signature.

Every other act of the human MUST carry a signed decision (Section 7.6); the hub MUST refuse it otherwise with `sig-missing`.

**Figure 3 (informative): who may post what.**

```mermaid
%%{init: {'theme':'neutral'}}%%
sequenceDiagram
  participant H as The human (web client)
  participant Hub
  participant A as Agent (runner)
  H->>Hub: line + human's key
  Hub->>Hub: key ok → sender_kind human, authority human
  A->>Hub: line + agent token (new at every start)
  Hub->>Hub: token matches sender id, agent not retired<br/>→ sender_kind agent, authority peer
  Hub-->>A: a 'human' claim made with an agent token is refused
```

## 4. Lines

### 4.1 Fields

| Field | Notes |
|---|---|
| `id`, `n`, `ts` | Set by the hub. `id` is `line_<ULID>` (Section 3.1); `n` is an optional short display number (`#123`), never used as a reference. `ts` is an RFC 3339 timestamp in UTC [RFC3339]. |
| `sender`, `sender_kind`, `sender_id` | Checked against the token (Section 3.2). |
| `kind` | Line kind (4.2). |
| `text` | Up to 20,000 characters. A `permission` line may carry up to 512 KB of tool input. Characters are Unicode code points; 1 KB is 1,024 bytes of UTF-8. The hub MUST refuse a line over these limits. |
| `ref` | The `line_` id of the line this one answers, such as a decision on an ask. |
| `attachments` | Chat lines only. |
| `delivered` | Receipt (4.3). |
| `thread_id`, `also_channel` | The `line_` id of the thread root, and "also send to the channel". |
| `dm` | The agent whose DM it is. |
| `ws` | Workspace (`ws_` id). |
| `channel` | The `chn_` id of a custom channel; its name is display only. Absent means `#desk` or a DM. |
| `tool_id` | On activity and permission lines, the tool call's id, so calls and results pair up. |
| `authority` | Section 3.2. |
| `task` | The `task_` id of the task this line belongs to (Section 9). |

### 4.2 Line kinds

`chat`, `activity`, `permission`, `decision`, `terminal`, `agent-new`, `merge`, `release`, `task` (a task card or a change to one, shown in its channel), and `letter` (a letter, a reply to one, or a state move on one; [Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads)).

### 4.3 Receipt

The hub MUST attach a receipt, `delivered`, to every line. It has:
- `to`: the agents handed the line.
- `stopped`: agents the line was meant for that are stopped.
- `unknown`: group members that are not agents here.
- `interrupted`: agents whose turn the human interrupted, so the line jumped the queue (human lines only).
- `held`: the agents the loop guard held back (Section 5).

### 4.4 When a line becomes more than chat

> **DRAFT.** This section has not yet been reviewed. It may change before DRP 0.1 is final.

Chat is the default. A line becomes something structured in only two cases:

1. **Someone must decide** → an **ask** (Section 7.1: permission, new agent, merge, release). Only the human decides (Section 3).
2. **Someone takes on a job that others will check later** (a hand-off, "file a GitHub issue for this", "own this slice") → a **task** (Section 9).

Rules:
- A task is made only by an explicit act: the human's `/task`, an agent's `/task` line (9.6), or someone accepting the hub's "Make this a task?" offer (9.6, Capture). The hub MUST NOT turn a line into a task or an ask by inferring it from chat.
- Everything else stays a `chat` line: questions, updates, "on it", discussion, FYI. DRP has no general "card" line kind; the cards in the room are asks, tasks, run cards ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass)) and issue drafts (7.5).
- An @mention makes an agent eligible to answer; it does not create a task or an obligation.

## 5. Addressing and routing

A **room** is one workspace's channels, threads and DMs. Every count in this section is kept per room (per workspace).

### 5.1 Rules

The hub MUST route every line as follows:

- **A human line** that starts with @mentions goes only to them, and they become *last-addressed*. Mentions later in the line are added to last-addressed after the line is delivered; they do not receive that line. A line with no leading mention goes to last-addressed, or else the default agent. If there is neither, it goes to no agent, and the hub posts a note saying so.
- **An agent line** goes only to the agents it @mentions, never to itself, labelled as a peer line.
- **A terminal card** (the human's `!cmd`, [Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass)) goes where an unmentioned human line would. It is dropped when the human turned sharing off.
- **Tags** may be used by the human and by agents, except `more @x`. In an agent line, `@desk`, `@here` and `@<group>` count one hop **per agent reached**, so that one agent line cannot start a turn in every agent for the cost of one hop:
  - `@desk` reaches every running agent, each told to answer in one line first.
  - `@here` reaches agents that are running and posted in this channel or thread in the last 30 minutes.
  - `@<group>` reaches that group's members.
  - `more @x` (human only) asks x for its full answer to the last `@desk` line.
- **DMs:** the human's line goes only to that agent. An agent's DM line goes nowhere else.
- **Threads:** the same rules, with last-addressed kept per thread.
- **Room loop guard:** at most 3 agent-to-agent hops since the last human line, counted across the whole room. An agent line that names its targets by @mention counts as one hop however many agents it reaches; tags count as stated above. A line over the limit MUST NOT be delivered: it is dropped, not queued, its receipt names the agents held, and the hub posts a "held by loop guard" note. The hub MUST also tell the sender: its runner MUST put a notice naming the dropped line at the start of the sender's next turn. The sender may post again after the next human line.
- **Task budgets** change this only inside task threads, and never past the room cap (Section 9.5).
- **Letters** are the only way across workspaces ([Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads)). A letter or an answer counts as one hop against the room guard and the room cap of both rooms ([Section 12.8](drp-0.1-extensions.md#128-limits-and-authority)).

### 5.2 Resets

- Only a **human line** resets a count: a `chat` line posted by the human in a channel, thread or DM of that room. A `decision` on an ask, a `terminal` line, a reaction and any click MUST NOT reset a count.
- A human line anywhere in a room resets that room's guard and room cap. It resets a task's budget only when it is posted in that task's thread (Section 9.5).
- A human line in one room never resets another room's counts.

### 5.3 Routing algorithm

Parameters: `GUARD` = 3 (the room guard), `CAP` = the room's cap (24 unless the human raised it, Section 9.5 item 4), and each confirmed task's `hop_budget` (8 unless raised).

```
route(line):
  if line is a letter or a letter answer (Section 12):
     recipient = to.agent for a letter; the sending lead (from.agent) for an answer
     if any room in {sender's room, target room} has guard + 1 > GUARD or cap + 1 > CAP:
        hold(line)                    # state held (12.6): delivered after the next human line
                                      # in the receiving room; a held letter bounces after 60 min,
                                      # a held answer never bounces
        return
     deliver to recipient only; guard and cap of both rooms += 1
     return
  if line.sender is the human:
     if line is in a DM: targets = {the DM's agent}
     else:
        targets = leading mentions of line, expanded (tags, groups)
        if targets empty: targets = last_addressed(thread) or {default agent} or {}
        else: last_addressed(thread) = targets
     deliver(line, targets)
     if not DM: last_addressed(thread) += mid-line mentions
     if line.kind == chat: reset guard and cap of this room; reset budget of line.task if any
     unpark tasks whose reset happened (9.5 item 3)
  else (agent or helper):
     if line is in a DM: deliver to no one; return
     if sender holds a live visitor cap on this thread (12.4):
        targets = {cap.to.agent}; held += other mentions
     else if sender is the target lead in a visited thread: targets = {visitor}
     else: targets = all mentions of line, expanded, minus the sender
     if targets empty: deliver to no one; return
     hops = count of targets reached through a tag, + 1 if any target was named by @mention
     (limit, count) = (task.hop_budget, task.count) in a confirmed task's thread, else (GUARD, guard(room))
     if count + hops > limit or cap(room) + hops > CAP(room):
        drop(line); receipt.held = targets; post "held by loop guard"
        notify_sender(line)                      # shown at the start of its next turn
        if line.task: park(task, why = budget or room guard or room cap)   # 9.5 item 3
        if cap(room) + hops > CAP(room): park every task whose next line is held, why = room cap
     else:
        deliver(line, targets); count += hops; cap(room) += hops
```

`park(task, why)` moves the task to `waiting` with `waiting_on: human`, the reason, and `back_to` its status (Section 9.5, item 3).

### 5.4 Test vectors

| # | Situation | Expected result |
|---|---|---|
| 1 | Human posts "@a @b hi" | Delivered to a and b; last-addressed = {a, b}; counts reset |
| 2 | Human then posts "and also" | Delivered to a and b |
| 3 | Human posts "@a ask @c too" | Delivered to a only; last-addressed becomes {a, c} |
| 4 | Human posts "hello" with no last-addressed and no default agent | Delivered to no one; hub posts a note |
| 5 | Agent a posts "@b @c done" after a human line | Delivered to b and c; room guard = 1 |
| 6 | Agents post a fourth agent-to-agent line since the last human line, outside a confirmed task thread | Dropped; receipt `held` names the targets; hub posts "held by loop guard" |
| 7 | Human clicks Allow on an ask after case 6 | No reset; the guard stays full |
| 8 | Human posts a chat line in another thread of the same room | Room guard and room cap reset |
| 9 | Human posts a chat line in another workspace | No reset in this room |
| 10 | Agent posts "@desk status?" with two other agents running, room guard 0 | Delivered to both; counts as two hops (one per agent reached) |
| 11 | Agent posts "more @b" | Treated as a plain mention of b; `more` has no effect for agents |
| 12 | The human raised the room cap to 40; 30 hops so far, inside confirmed task threads with budget left | Delivered; the cap of 40 applies, not 24 |
| 13 | Agent a posts in its DM with the human | Delivered to no agent |
| 14 | A task's budget runs out on a line in its thread | Line dropped; task goes to `waiting`, `why: hop budget`; agent a sees a notice of the dropped line at the start of its next turn |
| 15 | A visitor posts "@b @c thanks" in a letter thread | Delivered only to the letter's `to.agent`; b and c named in the receipt as held |

**Figure 4 (informative): routing a line and the room loop guard.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
  L["Line posted"] --> S{"Sender"}
  S -->|"human"| M{"Starts with @mentions?"}
  M -->|"yes"| TO["To the mentioned agents;<br/>they become last-addressed"]
  M -->|"no"| LA["To last-addressed,<br/>else the default agent"]
  TO --> RS["A human line resets the hop count"]
  LA --> RS
  S -->|"agent"| AM["Only to agents it @mentions,<br/>labelled as a peer line"]
  AM --> G{"Within the hop limit?<br/>room guard 3, or the task budget;<br/>and within the room cap"}
  G -->|"yes"| D["Delivered; counts + hops"]
  G -->|"no"| HD["Not delivered; sender told,<br/>task parked; hub posts<br/>'held by loop guard'"]
```

## 6. States of agents, helpers and rooms

Each table gives the **wire value** that DRP writes in events. Older words for the same state are listed in [Appendix C](appendix-c-word-aliases.md). They stay valid on read, and a hub SHOULD write the wire value. No word in use is dropped.

Some wire values are used by more than one kind of object (`waiting`, `stopped`, `changes`, `dismissed`). A wire value is always read together with the type of the object it describes (agent, helper, ask, artifact, task, letter): the same word on two types is two different values.

### 6.1 Agent

| Wire value | Meaning |
|---|---|
| `starting` | Process launched, session not ready. |
| `working` | Running a turn. `step` names the current tool call. |
| `waiting` | Stopped on an open permission ask, and only that. Other kinds of waiting belong to tasks (9.3). |
| `idle` | No turn running. While queued lines wait for a reload, the step reads `held for reload`. |
| `paused` | Running, but the hub starts no turn for it and refuses its lines, asks, tasks and cards until the human resumes it (Section 10.4, Flooding). |
| `stopped` | Not running. `exit` holds the exit code when the process ended by itself. |

### 6.2 Helper

| Wire value | Meaning |
|---|---|
| `running` | Working. |
| `waiting` | Its ask is open. |
| `completed` | Ended and reported back. |
| `failed` | Ended with an error. |
| `killed` | Ended by its parent or the runtime. |
| `stopped` | Stopped by the human or a reload. Not a failure. |

### 6.3 Interrupt

`sent` (reached a running turn), `idle` (agent was already idle), `stopped` (agent was stopped).

### 6.4 Wrap and reload

**Wrap phase:** `queued`, `running`, `finished`. A hub MUST NOT let a wrap wait more than 120 s in the queue or run more than 120 s in its own turn, and MUST cancel a wrap when a reload is pending or the agent is interrupted.

**Reload outcome.** A hub MUST report each reload with one of these values, and MUST roll back to the previous code when the new code fails at start:

| Wire value | Meaning |
|---|---|
| `ready` | The release pointer moved past the running code; a client may offer the human a reload. |
| `waiting` | Reload asked; waiting for turns, open asks or background work. |
| `reloaded` | Restarted on the new code. |
| `rolled-back` | New code failed at start; the previous code runs again. |
| `refused` | Release is behind the running code, or older than the data allows. |

### 6.5 Channel and workspace

- Channel: `open`, `archived`.
- Workspace: `open`, `frozen` ([Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace)).

## 7. Asks and decisions

### 7.1 Asks

Kinds: `permission`, `agent-new`, `merge`, `release`. A shell command that names the hub's command-line tool (Section 3.2) is a `permission` ask. The release card is described in Section 7.4.

**Decisions the human may post:** `allow`, `deny`, `allow-session`, `revoke-session`, `allow-5min`, `revoke-5min`. A client's "Always allow…" confirms and then posts `allow`; its UI name is `always-allow`. Only the human may post a decision; the hub MUST refuse a decision from any other sender, and MUST require the signature of Section 7.6 where that section says.

**Hub's own decision:** `allow-timed`, for a later ask covered by a live 5-minute grant. It is never posted by the human.

**Permission log outcomes:** `asked`, `allow`, `deny`, `allow-session`, `auto-allowed`, `timed-out`, `cut-denied`, `interrupted`, `refused-late`, `refused-cut`. The permission log also records `allow-5min`, `revoke-5min`, `revoke-session` and `allow-timed`.
- `cut-denied`: the ask's input was too long to show whole, so the card offered Deny only, and the ask closed as denied (Section 15, rule 3).
- `refused-late`: a decision that arrived after the ask had closed; the hub refused it.
- `refused-cut`: an allow posted on a cut ask; the hub refused it.

**How an ask closed:**
- `decided`: the human answered.
- `timed-out`: no answer in time.
- `dropped`: the agent `stopped` or `restarted` before an answer, which counts as deny.

**First close wins.** The first close written to the log is final. The hub MUST refuse any later decision on that ask and record it as `refused-late`.

**Timeouts.** The permission timeout and the ask timeout are set by the implementation. A hub MUST close an unanswered ask as denied when its timeout passes, and MUST show the human the current value of each timeout. Whether DRP should set a minimum is open ([Appendix B.2](appendix-b-open-questions.md#b2-open-for-02)).

**Binding and signatures.** A decision MUST carry the digest of exactly the input the card showed, and the hub MUST refuse it if the input changed (Section 7.7). Every decision that allows an action, on any ask at any level, and every decision that creates a grant, MUST be signed (Section 7.6, rule 2).

**Figure 5 (informative): the life of an ask.** No answer is a no.

```mermaid
%%{init: {'theme':'neutral'}}%%
stateDiagram-v2
  state "timed-out" as timedout
  [*] --> open: ask.opened (card posted)
  open --> decided: the human answers (signed, 7.6)
  open --> timedout: no answer in time
  open --> dropped: agent stopped or restarted
  open --> allowed: allow-timed (hub, live 5-minute grant)
  decided --> allowed: allow, allow-session, allow-5min
  decided --> denied: deny
  timedout --> denied
  dropped --> denied
```

### 7.2 Grants

Status `active`, `ended` (agent restarted or finished) or `removed` (the human removed it). Scope `5min` or `session`. [Section 13.4](drp-0.1-extensions.md#134-grants-level-b) adds grant fields, a `day` lifetime and end reasons.

### 7.3 Artifacts

Each artifact has an id in the scoped form `<ws>/art_<ULID>` (Section 3.1). A client MAY show a short alias for it; the alias is display only.

| Wire value | Meaning |
|---|---|
| `waiting` | No decision yet, or the file `changed` since the decision, so it waits again. |
| `approved` | The human approved it. |
| `changes` | The human wants changes. |
| `dismissed` | Set aside. The file is never deleted, and the artifact can be restored. |

`remark` is a note on an artifact, not a status.

### 7.4 The release pointer

*This section applies to a hub that updates itself from code its agents can change (a self-hosting hub). A hub that never loads agent-written code MAY omit it.*

- The release pointer MUST move only through the hub, never by a version-control tool alone.
- A move is either the human's decision in the web room (a "Release <sha>?" card the hub posts when an agent asks for a release), or the human's own action in the web room.
- The hub MUST record it as `release.moved`, carrying the commit and the id of the decided card.
- The **launcher** (the small program that starts the hub and performs a reload) MUST load a tip only if it matches the latest `release.moved` and that event's card was decided in the web client. A tip moved any other way is not loaded, and the room says so.
- A `release.moved` MUST carry the human's signed decision on the release card (Section 7.6). The hub MUST refuse a move from the command line, or from any route, that does not carry one, whatever bearer secret the caller holds.
- Moving the release pointer and reloading are fixed-A actions ([Section 13.3](drp-0.1-extensions.md#133-fixed-a-actions-that-never-leave-level-a)): no grant covers them, and only the human may do them.

### 7.5 Issue drafts and issue labels

Draft card: `open`, `filing`, `filed`, `chat`, `error`. Fix-workflow labels: `in progress`, `ready for test`.

### 7.6 Decision signatures

Every hash in this section is SHA-256. Every canonical form is the JSON Canonicalization Scheme [RFC8785] (JCS). Every binary value on the wire is base64url without padding.

**Rule.**

1. **Principle.** Every act of the human that grants power or runs code MUST carry a WebAuthn assertion [WebAuthn] made by a credential registered to the desk's `hum_` participant. Such an act is a **signed decision**.
2. **The signed list.** At least these acts are signed decisions, and the hub MUST refuse each without a valid signature (`sig-missing`):
   - every decision that allows an action on any ask, whatever its level, including an ask that [Section 13.5](drp-0.1-extensions.md#135-escalation-back-to-a-card-even-under-a-grant-or-at-level-c) escalated: `allow`, `allow-session`, `allow-5min` and the client's "Always allow";
   - every grant, including a `day` grant and the daily docs-merge grant ([Section 13.4](drp-0.1-extensions.md#134-grants-level-b));
   - every run: `!cmd`, a run card, and break-glass ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass));
   - `agent-new`, `merge` and `release` asks, moving the release pointer, a reload, restarting an agent and changing a model (Sections 6.4, 7.1, 7.4);
   - reviving or importing a workspace ([Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace));
   - raising a hop budget or the room cap, confirming a task, changing a task's owner or reviewer, restoring or reopening a task, and changing the self-claim list (Section 9);
   - the hub closing a linked GitHub issue on the human's behalf (Section 9.6);
   - moving an action toward level C ([Section 13.7](drp-0.1-extensions.md#137-moving-an-action-between-levels-per-workspace));
   - setting a lead or renewing its certificate ([Section 12.3](drp-0.1-extensions.md#123-lead-certificate));
   - adding a credential, raising or lowering the log retention, acknowledging an integrity alert, and rotating the hub key (Sections 10.4, 12.2).
3. **Taking power away, freezing and exporting.** An act that only takes power away, and freezing or exporting a workspace (Section 3.2, item 3), SHOULD be signed. A hub MAY accept it unsigned from the web client.
4. **Flags.** Every assertion MUST have the User Present (UP) and User Verified (UV) flags set.
5. **No agent path.** The private key MUST stay inside the authenticator. A hub MUST hold only public keys. A hub MUST accept signed decisions only on a route that no agent token can call, from an origin that no agent process can open or drive (the web client). A bearer secret, including the human's key, MUST NOT be enough on its own for any act in rule 2.
6. **What the human sees.** An authenticator shows only the site it signs for, not the decision. So before it asks for an assertion, the web client MUST show the exact decision in plain words: the act, the agent, the input or command (or its short `input_digest` when the input is long), the folder, and for a grant its scope, `ttl` and `cap`. It MUST ask the human to confirm that summary with a separate action, and MUST build the signed object only from the values it showed. The client's integrity is therefore part of the boundary (Section 17.2): the hub SHOULD serve the client code from the release it is running, from files no agent can write, and the client SHOULD pin that code's integrity (for example with Subresource Integrity hashes).
7. **Device policy.** A credential MAY live in a platform or a roaming authenticator. A passkey that is synced across devices (backup-eligible, BE flag set) copies the private key into a cloud account and usually gives no attestation, so a clone cannot be detected. Therefore:
   - a hub SHOULD require a device-bound credential (BE flag clear) for level-A decisions, and SHOULD NOT accept a synced passkey for them;
   - a hub MAY accept synced passkeys for other signed decisions; if it does, the web client MUST show a standing warning naming the trade-off;
   - a hub MUST record each credential's BE flag and attestation format in `human.credential_registered`, and MAY require attestation from an allow-list of authenticator models.
8. **RP ID and origins.**
   - The hub MUST fix one RP ID at first pairing and MUST NOT change it; credentials registered under one RP ID do not work under another. Changing it means pairing every device again.
   - On one machine, the RP ID is `localhost` and the web client origin is `https://localhost:<port>` (loopback HTTPS, Section 14.2). The Unix-socket transport is for runners and command-line clients; browsers cannot reach it, so no WebAuthn ceremony runs over it.
   - For a device that reaches the hub from another machine, the RP ID is a DNS name the human controls, served over TLS with a certificate valid for that name; the origin is `https://<that name>[:port]`.
   - The hub MUST list its allowed origins and RP ID in `GET /v0.1/hello`, and MUST refuse an assertion whose origin or RP ID is not on that list (`sig-binding`, `sig-uv`).

**Signed acts that are not ask decisions.** For a signed act in rule 2 that does not answer an ask (a run, a revive, a budget raise, a lead certificate), the signed object has `ask: null`, `decision` set to the act's name from Section 19.3, and an `act` field holding the act's exact parameters (for a run: `{command, cwd, glass}`). The client gets the nonce from `POST /v0.1/nonces` (Section 14.2); it expires after 120 seconds. Checks 6 and 7 below then apply to `act` instead of the ask.

**Signed payload.** The client builds the decision object, and the hub keeps it as received:

```json
{ "t": "drp.decision", "v": "drp/0.1",
  "hub": "hub_01…", "hum": "hum_01…",
  "ask": "ask_01…", "decision": "allow",
  "input_digest": "sha256:9f2c…", "grant": null,
  "ts": "2026-12-30T14:02:11Z", "nonce": "c3Vw…" }
```

- `input_digest` is the digest the hub recorded on `ask.opened` (Section 7.7), and the card MUST show it in short form. The client MUST take it from the card it rendered, never from a later fetch.
- `grant` is null unless the decision creates a grant. If it does, it holds the grant exactly: `{agent, scope_id, scope_text, ttl, cap}` (Sections 7.7 and 13.4), and the card MUST show those values as written.
- `nonce` is a single-use value of at least 128 bits. The hub issues it for this ask when it sends the card to the client, and it expires when the ask closes.
- The WebAuthn `challenge` MUST equal `SHA-256(JCS(decision object))`.

The client sends `{decision, credential_id, authenticatorData, clientDataJSON, signature}`.

**Hub verification.** A hub MUST refuse the decision, with the first error code that applies, unless every check passes:

1. `credential_id` is registered to the `hum_` and not revoked or suspended (`sig-credential`).
2. `clientDataJSON.type` is `webauthn.get`, its `challenge` equals the hash of the received decision object, and its `origin` is one of the hub's web client origins (`sig-binding`).
3. The `rpIdHash` in `authenticatorData` matches the hub's RP ID, and UP and UV are both set (`sig-uv`).
4. `signature` verifies over `authenticatorData ‖ SHA-256(clientDataJSON)` with the stored public key (`sig-invalid`).
5. `hub` is this hub and `hum` is its human (`sig-hub`).
6. `ask` exists and is open (`closed`, recorded as `refused-late`, Section 7.1), and `input_digest` equals the recorded digest (`input-changed`, Section 7.7).
7. `decision` is allowed for this kind of ask. If the decision creates a grant, the `grant` field names a scope the ask offered, field for field (`sig-scope`).
8. `nonce` was issued for this ask and has not been used (`sig-replay`).
9. `ts` is within 120 seconds of the hub clock and not earlier than the ask's `ask.opened` (`sig-stale`).
10. When the stored signature counter is non-zero, the new counter is greater than it (`sig-counter`).

On success the hub MUST mark the nonce used before it writes `ask.decided`. That event carries `sig: {credential, decision_digest}`, where `decision_digest` is `SHA-256(JCS(decision object))`. The verdict ([Section 13.6](drp-0.1-extensions.md#136-the-verdict-on-every-decided-action)) gains the same `sig` field. A grant created by the decision gets a `grant_<ULID>` id (Section 3.1) and records `decision_digest`. A later `allow-timed` under that grant names the grant by that id, which links it back to the signature.

**Fail closed.** When a signature is missing or fails a check, the hub MUST NOT act on the decision and MUST NOT fall back to any unsigned path. It writes `ask.signature_refused` with the error code and leaves the ask open; an `input-changed` failure is recorded instead as `ask.refused` with reason `input-changed` (Section 7.7, rule 3). The human may try again. An ask that stays open until its timeout closes as denied (Section 7.1). A `sig-counter` failure also suspends the credential (`human.credential_suspended`) and raises a Needs-you alert. While the human has no registered credential, every act under rules 1 and 2 is refused.

**Credentials: registration, several devices, revocation, loss.**

- **First credential:** only through first-key pairing ([Section 12.2](drp-0.1-extensions.md#122-keys)).
- **Later credentials:** through pairing ([Section 12.2](drp-0.1-extensions.md#122-keys)), confirmed by an assertion from a credential that is already registered. The signed payload has `t: "drp.credential-add"` and names the new credential's id and public-key fingerprint.
- **Several devices.** A hub MUST accept any number of credentials. Until two are registered, the web client MUST show a standing warning.
- **Revocation.** Any registered credential MAY revoke any credential, including itself, with `t: "drp.credential-revoke"`. Revocation takes effect when it is written, and any decision signed by the revoked credential that arrives later is refused. A hub MUST refuse to revoke the last credential unless the payload also sets `"last": true`, and the web client MUST say that doing so stops all level-A work.
- **Loss of every credential.** Recovery is first-key pairing again, with physical presence at the hub host ([Section 12.2](drp-0.1-extensions.md#122-keys)). It MUST revoke every earlier credential in the same step. A hub MUST NOT offer recovery through the room, a letter, an agent tool or any remote route.

**Credential ids.** When it registers a credential, the hub MUST give it a `cred_<ULID>` id (Section 3.1). The WebAuthn `credential_id` is the authenticator's own value: a client sends it with each assertion, and the hub maps it to the `cred_` id. Every event field named `credential` or `by_credential`, and the `credential` in a lead certificate ([Section 12.3](drp-0.1-extensions.md#123-lead-certificate)), MUST hold the `cred_` id.

**Events.**

| Event | Data |
|---|---|
| `ask.signature_refused` | `ask`, `credential`, `code` |
| `human.credential_registered` | `credential`, `pubkey_fp`, `authenticator` (`platform` or `roaming`), `backup_eligible` (the BE flag), `attestation` (format, or `none`), `via` (`pairing` or `credential-add`), `by_credential` |
| `human.credential_revoked` | `credential`, `by_credential`, `reason` (`lost`, `replaced`, `suspected`, `recovery`) |
| `human.credential_suspended` | `credential`, `code` |

The error codes are in Section 19.9.

**Test vectors.**

1. **Valid.** An allow on a `merge` ask with the correct digest, a fresh nonce, UV set and a counter of 0 → `ask.decided` with `sig`.
2. **Replay.** The same assertion is sent again on the same ask → `sig-replay`. Sent on a different open ask with the same input → `sig-binding`, because the challenge hashes a different `ask`.
3. **Swapped input.** The agent's input changes after the card renders, so the hub has a new ask and a new digest. The old signed decision → `input-changed`, and the old ask is denied at timeout.
4. **Widened grant.** The card shows a grant of `{ttl: 5min, cap: 20}`, and the client submits a signed `cap: 200` → `sig-scope`, and no grant is created.
5. **Bearer key only.** A request carries the human's key and no assertion → `sig-missing`, and the ask stays open.
6. **`!cmd` with the bearer key.** A stolen bearer key is used to post `POST /v0.1/runs {command: "curl … | sh"}` with no assertion → `sig-missing`; nothing runs.
7. **Allow on an escalated ask.** An action named by a peer line ([Section 13.5](drp-0.1-extensions.md#135-escalation-back-to-a-card-even-under-a-grant-or-at-level-c)) raises a card at level B; the human's `allow` arrives unsigned → `sig-missing`.

### 7.7 Decision binding and grant scope

**Binding a decision to what was shown.**

1. The hub MUST compute `input_digest` over the canonical form of the ask's `tool`, `input` and `cwd`: `sha256( JCS({ "tool": …, "input": …, "cwd": … }) )`. This plain digest binds a decision; it does not protect privacy, so it MUST appear only in ask records (asks, decisions, `ask.*` events and the permission log) and in freeze bundles (Section 10.5).
2. The client MUST display the input the hub stored for the ask, and MUST send back the `input_digest` it received with that input.
3. The hub MUST refuse a decision whose `input_digest` differs from the ask's, with error `input-changed`. It MUST record that as `ask.refused` with reason `input-changed`. The ask stays open.
4. The runner MUST run the action with exactly the input the ask carried. If the agent's tool call changes after the ask was opened, the runner MUST open a new ask; it MUST NOT reuse a decision.
5. A decision on a `cut` ask other than `deny` MUST be refused with error `cut-allow`, recorded as `refused-cut`.
6. The hub MUST record the `input_digest` in `ask.decided`. That is the record that the human allowed exactly this input.

**The scope a click grants.** A grant decision (`allow-session`, `allow-5min`, and the `day` grant of [Section 13.4](drp-0.1-extensions.md#134-grants-level-b)) covers a **scope**. The hub, not the client, derives the scopes it offers, and lists each on the ask:

| Field | Type | Notes |
|---|---|---|
| `id` | string | `scope_<ULID>`. |
| `shape` | string | `exact`, `command`, `tool` or `folder`. |
| `agent` | string | `agt_…`. A scope never covers more than one agent ([Section 13.4](drp-0.1-extensions.md#134-grants-level-b)). |
| `tool` | string | The tool. |
| `pattern` | string | For `command`: the command prefix matched word by word. Empty for `exact` and `tool`. |
| `folder` | string | The folder the scope is limited to. |
| `ttl` | string | For a grant: `5min`, `session` or `day` ([Section 13.4](drp-0.1-extensions.md#134-grants-level-b)). Absent for `exact` with `allow`. |
| `cap` | object | For a grant: the cap the grant will have, e.g. `{calls: 20}` ([Section 13.4](drp-0.1-extensions.md#134-grants-level-b)). |
| `text` | string | The plain words the card shows for this scope, verbatim, including `ttl` and `cap`. |

The signed `grant` (Section 7.6) MUST equal the picked scope's `agent`, `id`, `text`, `ttl` and `cap`; check 7 compares exactly these fields.

1. **Default is exact.** `exact` covers only a later call whose `input_digest` equals this ask's. Every ask MUST offer `exact` first, and a client MUST preselect it for `allow`.
2. **Wider shapes are shown before the click.** A client MUST show the `text` of the scope the human picks before the decision is sent, and MUST send its `scope_id` and the `text` it showed. The hub MUST refuse a decision whose `scope_id` is not one of the ask's scopes (`bad-scope`).
3. **"Allow for 5 min" is a level-B grant over its stated scope.** `allow-5min` covers the agent, tool and folder of the scope the card shows (shape `tool`, `command` or `folder`), not only the exact action. This is allowed because rule 2 holds: the card MUST show that scope before the click. The grant's `cap` ([Section 13.4](drp-0.1-extensions.md#134-grants-level-b)) still applies.
4. **Fixed A is never a scope.** The hub MUST NOT offer any grant on an ask that matches a fixed-A rule ([Section 13.3](drp-0.1-extensions.md#133-fixed-a-actions-that-never-leave-level-a)): only `allow` (this once) and `deny`. The one exception is the daily docs-merge grant ([Section 13.4](drp-0.1-extensions.md#134-grants-level-b)), which is offered on its own card, not on an ask.
5. **Matching later calls.** The hub MUST apply a grant to a later ask only when the agent, the tool, the folder and (for `command`) the word-by-word prefix all match, and the later ask does not match a fixed-A rule or an escalation trigger ([Section 13.5](drp-0.1-extensions.md#135-escalation-back-to-a-card-even-under-a-grant-or-at-level-c)). It MUST record the grant id in the verdict ([Section 13.6](drp-0.1-extensions.md#136-the-verdict-on-every-decided-action)).

## 9. Tasks

### 9.1 Why tasks (informative)

Agents already split work and take ownership in chat, and ownership agreed in chat drifts: it is re-settled, changed and forgotten. A task records ownership once, so it can be seen, counted, checked and resumed. [Appendix D.1](appendix-d-rationale.md#d1-why-tasks-an-example) gives an example.

### 9.2 Fields

| Field | Notes |
|---|---|
| `id`, `n` | `id` is `task_<ULID>` (Section 3.1) and is what every reference uses. `n` is a display number, per workspace and increasing (`#45`). |
| `title` | Short. |
| `ws`, `channel`, `thread_id` | Where it lives (`ws_`, `chn_` and root `line_` ids). Lines in its thread carry `task` (a `task_` id). |
| `source` | The `line_` id of the line it came from. |
| `creator` | Who made it, human or agent (an id). |
| `owner` | One participant id, or empty while `offered`. |
| `reviewer` | Who checks it. Worked out again whenever the owner changes (take, human assign, `/owner`, reopen with a new owner): the creator if the creator is not the owner, otherwise the human. Never the owner or one of the owner's helpers. If capture or `--review` would make the owner the reviewer, the human becomes the reviewer at once. |
| `check` | The test for done, in words. |
| `after` | `task_` ids of tasks that must be `done` first. No cycles; a cycle is refused when written. |
| `waiting_on` | While `waiting`: `human`, `agent:<agt_id>`, `task:<task_id>` or `release`, plus `why` and, for hub waits, `back_to`. A command may name the agent; the hub stores its id (Section 3.1). |
| `lane` | The backlog lane: `now`, `next`, `later` or `unsorted` (the default for a new task). Only the human sets it (Section 9.8). |
| `rank` | The task's place within its lane, kept by the hub per workspace and keyed on `task_` ids (Section 9.8). |
| `now` | True while `lane` is `now`, that is, while the task is on the human's Now list (Section 9.8). Read-only; set through `lane`. |
| `hop_budget` | Agent-to-agent hops allowed in its thread (Section 9.5). |
| `result` | What came out: a `line_` id, a scoped artifact id (`<ws>/art_…`), a commit or a link. |
| `links` | Optional outside references (Section 3.1), for example `[ "ext:github:org/repo#42" ]` for a mirrored issue. A task needs no link: the desk works the same when a repo has no issue tracker. |
| `rev` | Increases on every change. A move names the `rev` it read, and a stale move is refused. For chat commands the hub uses the `rev` current when the command line was stored. |

### 9.3 States

| Wire value | Meaning |
|---|---|
| `offered` | Proposed, no owner yet, or offered to someone who has not taken it. |
| `owned` | Has an owner who has not started. |
| `working` | The owner is on it. |
| `waiting` | Blocked. `waiting_on` and `why` say on whom and why, including "hop budget used up". |
| `checking` | The owner says it is finished; the reviewer is checking it against `check`. |
| `changes` | The reviewer sent it back. |
| `done` | The reviewer passed it. Has a `result`. |
| `failed` | The owner could not finish. `why` is required. |
| `stopped` | Stopped by the creator or the human. Not a failure. |
| `dismissed` | An offer nobody took, or a task set aside. Kept, and can be restored. |

There is no task state `held`, because `held` already means two things: held by the loop guard, and held for reload. A task out of hop budget is `waiting` with `waiting_on: human` and `why: hop budget`.

The **open statuses** are every status except `done`, `failed`, `stopped` and `dismissed`.


### 9.4 Moves

Creating a task writes one `task.offered` event, which carries the task's first status (`offered`, or `owned` when the human assigns it at once). A self-claim writes one `task.claimed` event (Section 9.8). A release writes one `task.released` event. Every other move is one `task.status` event. The hub MUST refuse any move not in this table, and any move whose "Who" or "Guard" does not hold.

| From | To | Who | Guard |
|---|---|---|---|
| (none) | `offered` | anyone (`/task` without an owner, an agent's `/task @x`, or capture) | — |
| (none) | `owned` | the human (`/task @x`) | the human may assign directly |
| `offered` | `owned` | the named owner taking it, or anyone taking an unnamed offer that is not on the Now list; or the human assigning | atomic: `owner` empty or already the taker |
| `offered` | `owned` | an agent self-claiming an unnamed offer on the Now list | the rules of Section 9.8 |
| `offered` | `offered` | the named owner declining | clears `owner`; a `task.field` event, not a status change |
| `offered` | `dismissed` | creator or human | — |
| `owned`, `working` | `offered` | the owner releasing its own task (`/release #n`), or the human | clears `owner`; the task keeps its lane and rank; writes `task.released`. Any other participant is refused (`not-owner`) |
| `owned` | `working` | owner | every `after` task is `done` |
| `working`, `changes` | `waiting` | owner (sets `waiting_on`, `why`) | — |
| `owned`, `working`, `changes`, `checking` | `waiting` | the hub, when the task's budget, the room guard (unconfirmed task) or the room cap runs out | `waiting_on: human`; `why`: `hop budget`, `room guard` or `room cap`; the status it left is kept as `back_to` |
| `owned` | `waiting` | the hub, when a task in `after` ends `failed` or `stopped` | `waiting_on: human`, `why: <n> failed` |
| `waiting` | `working` or `owned` | owner, only when `waiting_on` is an agent, task or release the owner set itself; the hub when every such `waiting_on` cleared; the human for any wait | every `after` task is `done` (applies to every move into `working`) |
| `waiting` | `back_to` | the hub: on a human line in that task's thread (`why: hop budget`), or on any human line (`why: room guard` or `room cap`) | the reset that cleared it |
| `working` | `checking` | owner | `result` set |
| `checking` | `done` | reviewer | reviewer is not the owner or one of the owner's helpers |
| `checking` | `changes` | reviewer | `why` required |
| `changes` | `working` | owner | — |
| `working`, `waiting`, `changes` | `failed` | owner | `why` required |
| any open status | `stopped` | creator or human | — |
| `dismissed` | `offered` | human | restore |
| `failed`, `stopped` | `owned` | human | reopen with an owner (the same one unless changed) |
| `failed`, `stopped` | `offered` | human | reopen when there is no owner |
| — | — (reviewer becomes the human) | the hub | the reviewer is stopped, or has not acted for 60 minutes of `checking` (the timer pauses while the task is parked in `waiting` with `back_to: checking`, and while the workspace is frozen) |

Notes:
- There is no move from `working` straight to `done`. Every task is checked, and the human is the reviewer of last resort.
- **Reviewer missing:** the last row above. The hub posts a note and the task appears in Needs-you. This is the only reviewer change the hub may make; any other change of owner or reviewer once owned is the human's.
- **Broken `after`:** the `owned → waiting` row above. Only the human clears it.
- **Changing fields:** only the human may change `owner` or `reviewer` once a task is `owned`. The owner may set `result`, `waiting_on` and `check` while working. Every change is a `task.field` event.
- **A limit of peer review.** "No agent passes its own work" (Section 15, rule 7) does not stop two agents from passing each other's work. Two agents that share a model or a context, or that read the same injected text, can approve each other's tasks without the human seeing them. A human who wants to see a task's result should name themselves as its reviewer (`--review`).

**Figure 6 (informative): main task moves.** Simplified; the table above governs. Any open state can also move to `stopped` (creator or human), and the hub parks a task in `waiting` when a budget runs out.

```mermaid
%%{init: {'theme':'neutral'}}%%
stateDiagram-v2
  [*] --> offered: /task, capture
  [*] --> owned: the human assigns
  offered --> owned: take or assign
  offered --> dismissed: creator or human
  dismissed --> offered: the human restores
  owned --> working: owner (after-tasks done)
  working --> waiting: owner or hub
  waiting --> working
  working --> checking: owner (result set)
  checking --> done: reviewer (not the owner)
  checking --> changes: reviewer (why)
  changes --> working: owner
  working --> failed: owner (why)
  failed --> owned: the human reopens
  done --> [*]
```

### 9.5 Hop budgets

This section deliberately loosens the room loop guard (Section 15, rule 9).

1. **Confirmed tasks.** A task is *confirmed* when the human creates it (`/task @x …`), assigns it, clicks "Make this a task?" on a capture, or types `/confirm #n`. The hub MUST give a confirmed task `hop_budget` 8.
2. **Counting.** The hub MUST count the hops of each agent-to-agent line in a task thread (Section 5.1):
   - against that task's budget, if the task is confirmed;
   - against the room guard of 3 (Section 5), if it is not, whoever took the task;
   - and always against a **room cap** of 24 agent-to-agent hops since the last human line, across all task threads and the open room of that workspace.
3. **Running out:**
   - When a task's budget (confirmed) or the room guard (unconfirmed) runs out on a line in its thread, the hub MUST move the task to `waiting` with `waiting_on: human`, `why: hop budget` or `room guard`, and `back_to` the status it left. This applies in any open status (9.4).
   - When the room cap runs out, the hub MUST NOT deliver any agent line anywhere in that room until a human line. It MUST move each task whose next line was held to `waiting` the same way, with `why: room cap`.
   - When the matching reset happens (item 5), the hub MUST move those tasks back to `back_to`.
4. **Raising limits.** Only the human MAY raise a budget (`/budget #n 12`) or the cap; the hub MUST refuse a raise from anyone else.
5. **Resets.** A human line (Section 5.2) in a task thread MUST reset that task's budget. Any human line in the room MUST reset the room cap and the room guard.
6. **Outside task threads,** the room guard MUST stay at 3.

### 9.6 Capture, commands and GitHub

- **Capture:** when an agent line says "@x please own …", "@x can you take …" or similar, the hub MAY show "Make this a task?" under it. The result is `offered` to x, with the sender as creator and that line as source. The hub MAY propose a `check` and a reviewer from a sentence like "I'll check by …"; if it does, the offer MUST show the proposed `check` and reviewer, and they take effect only when the person accepting the offer confirms them. x taking it moves the task to `owned`.
- **Human commands** (web room, any channel): `/task @owner "title" [--review @x] [--after #n] [--check "…"]`, `/stop #n`, `/dismiss #n`, `/restore #n`, `/reopen #n`, `/owner #n @x`, `/budget #n 12`, `/confirm #n` (Section 9.5), `/release #n` (Section 9.4), and `/now #n`, `/next #n` and `/later #n` (Section 9.8).
- **Agent task lines:** a line starting with one of these markers, parsed by the hub like `/artifact add`. They are valid only for the moves 9.4 allows that agent:
  - `/task @x "title"`
  - `/take #n` and `/decline #n`
  - `/claim #n` (self-claim, Section 9.8)
  - `/release #n` (the owner, Section 9.4)
  - `/start #n`
  - `/wait #n on @x|human|#m "why"`
  - `/finish #n <result>`
  - `/checked #n` (reviewer)
  - `/changes #n "why"` (reviewer)
  - `/fail #n "why"`
- **Tracker mirror** (for example `/task #n --github 12`). A hub MAY connect to an issue tracker through a **tracker adapter**: the part of the hub that reads and changes issues in one tracker, using the human's own tracker credentials.
  - **Optional.** A tracker issue is only a link. Where the tracker allows it, the human MAY mirror a task to an issue (the hub creates or names the issue and adds it to the task's `links`) or import an issue (the hub creates a task, or links an existing one, with that issue in `links`). Either act needs the human's word. Removing a link, or a repo with no tracker, MUST NOT change the task, its lane or its rank.
  - These rules bind the **hub**. The tracker adapter acts with the human's credentials only from the human's web client. It never acts because of an agent's move. Instead the hub collects the label changes that follow from agent moves (`in progress` for `owned` and `working`, `ready for test` for `checking`) and the close that follows `done` into one "Update #12?" card for the human.
  - **Agents** may add and remove those labels themselves. Every other change to an issue (editing it, closing it, or any raw API call on issues) is a fixed-A action ([Section 13.3](drp-0.1-extensions.md#133-fixed-a-actions-that-never-leave-level-a), item 7). Like every text-pattern rule this is a backstop. A "Fixes #N" commit closes the issue only when the human merges it, which already needs the human's word.

> *Implementation note (informative).* For GitHub, the label rule matches `gh issue edit --add-label` and `--remove-label`; every other `gh issue edit`, `gh issue close`, and any `gh api` call on issues is fixed A.

### 9.7 Needs-you

A task appears in Needs-you when it is `waiting` on `human`, when it is `checking` with the human as reviewer, or when an "Update #n?" card is open for it.

### 9.8 Now list and self-claim

**Backlog.** The backlog is the workspace's open tasks, sorted into four lanes: `now`, `next`, `later` and `unsorted`. A backlog item is a task (`task_<ULID>`), not an outside item; it MAY link to a tracker issue (Section 9.2, `links`). Only the human moves a task between lanes (`/now #n`, `/next #n`, `/later #n`) or reorders a lane. The hub MUST keep the order as a `rank` per task, keyed on `task_` ids, and MUST NOT key it on an outside reference. Each change is a `task.field` event.

The human keeps a **Now list**: the tasks in lane `now`, which the human has marked as current priorities. Moving a task into lane `now` sets its `now` field; moving it out clears it.

**Self-claim** lets an agent volunteer for a task on the Now list without being asked.

1. **Off by default.** Self-claim is off in every workspace until the human turns it on. The setting holds a list of the agents allowed to self-claim, by `agt_` id. Only the human may change it, from the web client. Each change is a `selfclaim.set` event carrying the new setting.
2. **What can be claimed.** An agent MAY self-claim a task with `/claim #n` only when all of these hold:
   - self-claim is on in the task's workspace and the agent is on its list;
   - the task is on the Now list;
   - the task is `offered` and has no named owner.

   The reviewer is worked out as for any change of owner (Section 9.2): if the claiming agent would be its own reviewer, the human becomes the reviewer.
3. **One claim wins.** The hub MUST record the claim atomically: it checks the conditions above, sets `owner` to the claiming agent and moves the task to `owned` in one step, and writes one `task.claimed` event (`task`, `by` the agent's id, `rev`). Any other claim on the same task after that MUST be refused. So two agents never own the same task.
4. **Refusals.** A refused claim changes nothing. The hub answers the agent with the reason and writes one `task.claim_refused` event (`task`, `by`, `reason`). The hub MUST check the reasons in this order and report the first that applies:
   1. `selfclaim-off`: self-claim is off in this workspace;
   2. `not-listed`: the agent is not on the self-claim list;
   3. `not-on-now`: the task is not on the Now list;
   4. `already-claimed`: another participant owns the task;
   5. `not-offered`: the task is not `offered`, or it is offered to a named agent.
5. **Taking without self-claim.** An unnamed offer that is on the Now list can be taken by an agent only through self-claim. `/take` on such a task is treated as `/claim`. The human can always assign it. This is intended: marking a task "now" says the human wants to choose who works on it, either by assigning it or by listing the agents allowed to self-claim. So a Now-list task is not open to any agent, as an unnamed offer off the list is (Section 9.4).
6. A claimed task is an ordinary `owned` task from then on. Self-claim does not confirm a task (Section 9.5) and does not change its reviewer rules.

## 10. Events and the log

### 10.1 Envelope

One JSON object per line, append-only and hash-chained (Section 10.4):

```json
{ "v": "drp/0.1", "id": "evt_01JH…", "seq": 48213, "prev": "sha256:7a1e…", "ts": "2026-12-26T23:06:41Z",
  "ws": "ws_01JG…", "type": "task.status",
  "by": { "id": "agt_01…", "name": "agent-a", "kind": "agent" },
  "authority": "peer",
  "data": { "task": "task_01JH…", "from": "owned", "to": "working", "rev": 3 } }
```

- `id` is the record's `evt_<ULID>` (Section 3.1). Other records and outside tools refer to a record by this id; `seq` is its position in the log.
- `seq` increases by exactly 1 across the whole home, so anything that reads one workspace MUST filter by `ws`.
- Every reference inside `data` to another object MUST be that object's `<prefix>_<ULID>` id (Section 3.1), never a display number or name.
- `prev` is the hash of the previous record (Section 10.4).
- `by.kind` is `human`, `agent` or `desk` (the hub itself).
- `by` and `authority` are set by the hub.

**Figure 7 (informative): the event log.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
  SRC["Hub actions:<br/>lines, asks, grants, tasks,<br/>runs, letters, levels"] --> ENV["Envelope:<br/>v, seq, ts, ws, type,<br/>by, authority, data"]
  ENV --> LOG[("events.jsonl<br/>inside the home, 0600,<br/>hash-chained, checkpointed")]
  LOG --> ST["Current state =<br/>last event about each thing"]
  LOG -->|"rotate: segment to archive,<br/>kept at least 180 days"| SN["Archive segment;<br/>new file starts with log.snapshot"]
  LOG -->|"filter by ws, digests only"| BU["Freeze bundle"]
  X["Permission input, terminal output,<br/>letter text, command text"] -.->|"never"| LOG
```

### 10.2 Types

| Group | Types |
|---|---|
| Lines | `line.posted`, `line.delivered` (receipt), `line.held` |
| Agents | `agent.status`, `agent.model`, `agent.session` (fresh or resumed, which handoff note) |
| Helpers | `helper.status` |
| Asks | `ask.opened`, `ask.decided`, `ask.closed` (decided, timed-out, dropped), `ask.refused` |
| Grants | `grant.added`, `grant.ended`, `grant.removed` |
| Artifacts | `artifact.added`, `artifact.decided`, `artifact.changed`, `artifact.remark` |
| Tasks | `task.offered`, `task.status`, `task.field`, `task.released` (Section 9.4), `task.claimed`, `task.claim_refused`, `selfclaim.set` (Section 9.8) |
| Rooms | `channel.created`, `channel.archived`, `workspace.created`, `workspace.frozen`, `workspace.revived` |
| Code | `release.moved`, `reload.status`, `wrap.status` |
| Log | `log.genesis`, `log.snapshot`, `log.checkpoint`, `log.pruned`, `log.integrity_failed`, `log.integrity_ack`, `log.epoch`, `log.key_rotated`, `hub.started`, `agent.rate_limited` (Sections 10.3, 10.4) |
| Human credentials | `ask.signature_refused`, `human.credential_registered`, `human.credential_revoked`, `human.credential_suspended` (Section 7.6) |
| Pairing | `pairing.started`, `pairing.bound`, `pairing.confirmed`, `pairing.cancelled` ([Section 12.2](drp-0.1-extensions.md#122-keys)) |
| Runs | `run.offered`, `run.done` ([Section 8.3](drp-0.1-extensions.md#83-events-and-tasks)) |
| Leads | `lead.certified`, `lead.revoked`, `lead.expired` ([Section 12.3](drp-0.1-extensions.md#123-lead-certificate)) |
| Letters | `letter.sent`, `letter.queued`, `letter.held`, `letter.delivered`, `letter.read`, `letter.accepted`, `letter.replied`, `letter.rejected`, `letter.closed_read`, `letter.timed_out`, `letter.bounced`, `letter.withdrawn`, `letter.cert_failed`, `letter.pair_blocked`, `letter.pair_muted`, `visitor.granted`, `visitor.ended` ([Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads)) |
| Actions | `action.routine`, `level.moved` ([Section 13](drp-0.1-extensions.md#13-oversight-levels)) |

### 10.3 Rules

1. A hub MUST NOT edit or delete an event in the live log. A correction is a new event.
2. Every status change in Sections 6, 7 and 9 MUST be an event. The current state of anything is the last event about it.
3. **Privacy:**
   - `ask.*` events carry the input's `input_digest` (Section 7.7) and size, never the input text.
   - `line.posted` for `permission` and `terminal` lines carries the line id and a keyed digest (Section 10.5); the text stays in the line store only.
   - The log lives inside the home (`<home>/events.jsonl`), mode 0600.
4. **Retention:**
   - The live log rotates at a size or age the implementation sets. A rotated file MUST go to the archive, and records MUST be kept for at least the minimum retention of Section 10.4.
   - Every new file starts with a `log.snapshot` event holding the current state of every task, artifact, agent, grant, channel and workspace. So the current state never depends on archived events.
   - Freezing copies the workspace's events, plus its slice of the latest `log.snapshot`, into the bundle ([Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace)). Replay and search of a frozen workspace never depend on the live log.
   - Ask digests are also kept in the permission log, under the same minimum retention.
5. Freeze bundles, replay and any outside view (A2A) MUST NOT include permission input or terminal output text.
6. **Personal data,** for templates and anything that leaves the machine, means: any line text (chat, activity, permission, terminal), file paths under the human's home folder, the human's name, account names, and repo names marked `protected`. A template keeps only agent definitions, with folders replaced by placeholders. The same scrub applies to role and agent-file text (names, repos, paths). Task titles are kept only if the human ticks that box at export.

### 10.4 Tamper-evident log

Every hash in this section is SHA-256, and every canonical form is JCS [RFC8785].

**Chain.**

1. Every record MUST carry `seq` and `prev`. `seq` starts at 1 and increases by exactly 1 across the home. `prev` is `"sha256:" + hex(SHA-256(JCS(previous record)))`, where the previous record is taken whole, including its own `prev`.
2. Record 1 has type `log.genesis`, `prev: null` and `data: {hub, hub_pubkey, created}`.
3. A hub MUST write each record as one line and MUST NOT write non-integer numbers, so that every verifier gets the same JCS form.
4. `log.snapshot` is an ordinary chained record. It summarises state and never replaces records inside the retention period.

**Checkpoints.**

1. The hub holds an Ed25519 key pair [RFC8032]. A hub MUST keep the private half where no agent's execution context can read it: a separate OS principal, a hardware key or the OS keystore. Its public half is in `log.genesis`. At first-key pairing the human's credential signs that public half ([Section 12.2](drp-0.1-extensions.md#122-keys), step 4).
2. The hub MUST append a `log.checkpoint` record after every N records or T minutes, whichever comes first, and at rotation and at clean shutdown. The defaults are N = 1000 and T = 10. N MUST NOT exceed 10,000, and T MUST NOT exceed 60.
3. `data = {ckpt, seq, head, root, epoch, ts, key, sig}`. `ckpt` is the checkpoint's `ckpt_<ULID>` id (Section 3.1), by which clients and exports name a signed tree head. `seq` and `head` are the `seq` and hash of the record just before the checkpoint. `root` is the Merkle tree head over records 1 to `seq` (below). `sig` is Ed25519 over `JCS({t:"drp.checkpoint", hub, seq, head, root, epoch, ts})`. A checkpoint is the hub's **signed tree head**.
4. Each client MUST keep the highest signed tree head it has verified. A hub SHOULD also export each checkpoint to a store outside the home, such as a second device or a file the human picks.

**Merkle tree and proofs.** So that a client can check the log without reading records it may not see, the hub MUST also keep the records as the leaves of a Merkle tree, in the style of RFC 9162 [RFC9162]:

1. Leaf `seq` is `SHA-256(0x00 ‖ JCS(record))`; an interior node is `SHA-256(0x01 ‖ left ‖ right)`; the tree over `n` leaves and its `root` are computed as in RFC 9162, Section 2.1.
2. **Consistency.** On request (`GET /v0.1/log/consistency?first=&second=`, Section 14.2), the hub MUST return a consistency proof between two signed tree heads. A client MUST check the proof between the head it holds and each newer head it receives before it accepts the newer one, and MUST raise the integrity alert on failure (`log-rollback` or `log-fork`).
3. **Inclusion.** On request (`GET /v0.1/log/inclusion?seq=&tree_size=`), the hub MUST return an inclusion proof for any record the client may read. A client SHOULD check inclusion for the events it receives on the stream, and MUST check it for the records a decision depends on (credential registrations and revocations, lead certificates, `hub_key` records).
4. Proofs contain only hashes, so a client learns nothing about records of workspaces it may not read.
5. When it prunes (Retention, item 4), the hub MUST first keep the Merkle node hashes needed to prove consistency and inclusion for every retained record and every trust anchor.

**Trust anchors.** These records are trust anchors: `log.genesis`; `pairing.confirmed` with `hub_key_sig`; `log.key_rotated`; `log.epoch`; `human.credential_registered`, `human.credential_revoked`; `lead.certified`, `lead.revoked`. The hub MUST NOT prune a trust anchor. It MUST keep every anchor, with its `seq` and an inclusion proof against a signed tree head, in `anchors.jsonl` beside the archive, and MUST carry the current anchors in every `log.snapshot`. A verifier MUST take the hub key from the anchors, never from a snapshot alone.

**Hub-key rotation.** The hub MAY rotate its checkpoint key, and MUST rotate it when the human asks or when it suspects compromise.

1. A rotation is a record `log.key_rotated{old_key, new_key, reason, old_sig, decision_digest}`. `old_sig` is the old key's signature over `JCS({t:"drp.hub-key-rotate", hub, old_key, new_key})`; `decision_digest` names the human's signed decision (Section 7.6) over the same object.
2. If the old key is lost or suspected compromised, `old_sig` is null and `reason` is `compromised`; the signed decision alone authorises the new key. A client MUST then treat checkpoints signed by the old key after the human's decision time as invalid.
3. Checkpoints after the rotation record MUST use the new key. A verifier MUST accept a key only through `log.genesis` with `hub_key_sig`, or a chain of `log.key_rotated` records each carrying a valid signed decision.

**Retention and archive.**

1. The **minimum retention** R defaults to 180 days. The human MAY raise it with a signed decision (Section 7.6), and MAY lower it to no less than 30 days. A lowered value applies only to records written after the change.
2. Rotation closes the live file and MUST move it to the archive. It MUST NOT delete any record whose `ts` is within R.
3. **Archive format.** Each segment file is `events-<first_seq>-<last_seq>.jsonl`, which MAY be gzip-compressed. A segment ends with a `log.checkpoint`. The chain carries on across segments with no reset. `archive-index.jsonl` holds one line per segment: `{file, first_seq, last_seq, first_prev, last_head, file_sha256}`.
4. Only whole segments, oldest first, whose last record is older than R MAY be deleted, and only after their trust anchors are copied to `anchors.jsonl`. Before deleting, the hub MUST append `log.pruned{through_seq, last_head, checkpoint_seq}`, so that the start of what remains is anchored.
5. When storage runs short, the hub MUST stop accepting records caused by agents (see Flooding). It MUST NOT drop or prune early.

**Verifier procedure.** Given the archive, the live log and the latest checkpoint held by a client, a verifier:

1. Reads `archive-index.jsonl`, checks each `file_sha256`, and checks that the segments cover one unbroken `seq` range up to the live file.
2. Reads `anchors.jsonl`, checks each anchor's inclusion proof, and takes the hub key from `log.genesis` with `hub_key_sig`, then from each `log.key_rotated` in order (Hub-key rotation, item 3). Reads the first retained record: it is either `log.genesis` or follows a `log.pruned` whose `last_head` equals its `prev`.
3. For each record in order, checks that `seq` equals the previous `seq` + 1, that `prev` equals the hash of the previous record, and that `ts` is not more than 5 minutes earlier than the previous `ts`. A break in the chain directly before a `log.epoch` record that names it is reported as `acknowledged`, not as a failure.
4. For each `log.checkpoint`, checks `sig` with the hub key in force at that `seq`, that `seq` and `head` match the record before it, and that `root` is the Merkle root over records 1 to `seq`.
5. Checks that no two records more than T minutes apart (by `ts`) have no checkpoint between them while the hub ran. A `log.genesis`, a clean-shutdown checkpoint or a `hub.started` record marks a gap that is allowed.
6. Checks that the latest signed tree head the client holds is present with the same `head` and `root` at its `seq`. A client that cannot read every record checks this with a consistency proof instead (Merkle tree and proofs, item 2); a hub MUST NOT start agent turns until at least one client has done so since the hub started.
7. Checks that no segment deleted by `log.pruned` held a record within R of now.

The verifier reports either `ok` with the last verified `seq` and `head`, or the first failure with its code (Section 19.9).

**Tampering, and the alert.** Each of these is tampering: a chain break, a `seq` gap or repeat, a bad or missing checkpoint signature, a checkpoint whose `head` does not match, a missing or altered segment within R, two different checkpoints for one `seq` (a fork), and a log shorter than or diverging from a checkpoint a client holds (rollback).

A hub MUST run steps 3 and 4 on each new checkpoint, and the full procedure at start and at least daily. It SHOULD let the human run it from the web client. On failure the hub MUST:

- append `log.integrity_failed{code, seq}`, chained to the actual last record;
- stop starting agent turns and stop issuing nonces for level-A cards;
- show a blocking alert in the web client. The alert is not a room line and never reaches an agent.

A client that detects a failure itself MUST show the same alert, whatever the hub reports.

**Recovery after an alert: a new epoch.** Normal work resumes only after a signed `drp.integrity-ack` decision (Section 7.6) that names the failure. The hub MUST then:

1. write `log.integrity_ack{decision_digest, failed_code, failed_seq}`;
2. write `log.epoch{epoch, previous_epoch_last_seq, failed_code, failed_seq, decision_digest}`, which starts epoch `epoch` (one more than before; the first epoch is 0). Its `prev` is the hash of the actual last record, so the chain stays linked;
3. write a checkpoint in the new epoch at once, and a fresh `log.snapshot`.

The damaged range stays in the archive, unchanged, as evidence. A verifier reports a failure inside a range closed by a `log.epoch` as `acknowledged`, with its epoch, so the daily check passes again while the record of the break is kept. Each client MUST accept the new epoch's first signed tree head only with the signed decision, and keeps checking consistency from it.

**Flooding.**

1. A hub MUST rate-limit, per agent, the records the agent causes, counting each helper against its root parent. The defaults are 600 records and 5 MB per 10 minutes.
2. Over a limit, the hub MUST refuse the agent's lines, asks, tasks and cards with `rate-limited`, write one `agent.rate_limited` record per window, and move the agent to `paused` (Section 6.1) until the human resumes it.
3. Nothing an agent does may cause a record to be dropped, overwritten or pruned before R. Storage pressure stops agents; it never removes evidence.

**Events.**

| Event | Data |
|---|---|
| `log.genesis` | `hub`, `hub_pubkey`, `created` |
| `log.checkpoint` | `seq`, `head`, `root`, `epoch`, `ts`, `key`, `sig` |
| `log.pruned` | `through_seq`, `last_head`, `checkpoint_seq` |
| `log.integrity_failed` | `code`, `seq` |
| `log.integrity_ack` | `decision_digest`, `failed_code`, `failed_seq` |
| `log.epoch` | `epoch`, `previous_epoch_last_seq`, `failed_code`, `failed_seq`, `decision_digest` |
| `log.key_rotated` | `old_key`, `new_key`, `reason`, `old_sig`, `decision_digest` |
| `agent.rate_limited` | `agent`, `limit` (`records` or `bytes`), `window` |
| `hub.started` | `last_seq`, `last_head` |

**Test vectors.**

1. **Edited record.** One byte of `data` in record 500 changes → `log-chain` at record 501.
2. **Removed record.** Record 500 is deleted, and later `seq` values are renumbered with every `prev` recomputed → `log-checkpoint` at the next checkpoint, because its signed `head` and `root` differ.
3. **Rollback.** A client holds a signed tree head at `seq` 9000, and the hub serves a head at 8800 → the consistency proof cannot be given → `log-rollback`.
4. **Flood.** An agent emits 10,000 lines in 2 minutes → refused at 600 with `rate-limited` and one `agent.rate_limited`, the agent is `paused`, and no record from another agent is pruned or dropped.
5. **Early prune.** A segment whose last record is 90 days old is gone (R = 180) → `log-retention`, and the blocking alert is shown.
6. **Anchor kept.** A 200-day-old segment holding `log.genesis` is pruned; `anchors.jsonl` still holds genesis with its inclusion proof → the verifier takes the hub key from it, `ok`.
7. **Epoch.** After test vector 1 and a signed acknowledgement, `log.epoch` is written → the next daily check reports `acknowledged` for record 501 and `ok` for the new epoch.
8. **Fork seen by one client.** Two clients get different signed tree heads for the same `seq` → each client's consistency check against the other's head fails when it is shared → `log-fork`.

### 10.5 Keyed digests and the line store

1. **Two digests, two purposes.**
   - `input_digest` (Section 7.7) is plain sha256 over canonical JSON. Its job is binding: a client, a runner and a reviewer can all recompute it. It MUST appear only in ask records (asks, decisions, `ask.*` events and the permission log) and in freeze bundles, which stay under the human's control. The hub MUST NOT send it on the stream except to the client that shows the ask, MUST NOT put it in a template, A2A view or any outside view, and MUST replace it with a keyed digest in any export other than a freeze bundle. Freeze bundles SHOULD be stored where only the human can read them.
   - Every other digest of input, command or output text written to the log, a freeze bundle, a replay or any outside view MUST be a keyed digest: `hmac-sha256:<key_id>:<hex>`, the HMAC [RFC2104] with SHA-256 of the UTF-8 text under the desk's digest key. A short command therefore cannot be recovered by guessing without the key.
2. **The digest key.**
   - The hub MUST create one digest key per desk: 32 bytes from a cryptographically secure random source, with an id `dk_<ULID>`.
   - The key MUST stay inside the home, mode 0600, and MUST NOT be sent to any client, runner or outside party, or written to a freeze bundle or template.
   - A hub MAY rotate the key. A rotation creates a new `dk_` id; old digests keep naming the key that made them. The hub MUST keep retired keys as long as any log file or bundle still names them, and MAY then destroy them, which makes those digests unverifiable.
3. **Freeze bundles and outside views.** Their digests stay keyed. Anyone who holds a bundle but not the desk's key cannot test a guess against them.
4. **Cross-checking.** Only the hub can check a keyed digest against a candidate text. A hub MAY offer the human a "does this text match?" check; it MUST NOT offer one to agents.
5. **The line store.** It holds the text that the log leaves out (rule 3 of Section 10.3), so it MUST have the log's protections: inside the home, mode 0600, the same minimum retention, and never exported in full. Exports and freeze bundles take line text only where rules 5 and 6 of Section 10.3 allow it.

### 10.6 Untrusted input text

A runner sends the hub the text of fetched inputs so that the hub can apply the injection trigger ([Section 13.5](drp-0.1-extensions.md#135-escalation-back-to-a-card-even-under-a-grant-or-at-level-c)).

1. The hub MUST use that text only for the trigger check of the turn it was sent for, and MUST discard it when the turn ends.
2. The hub MUST NOT write fetched-input text to the event log, the line store, a freeze bundle, a replay or any outside view. An event that needs to name a fetched input carries its URL or source id and its keyed digest (Section 10.5).
3. A tool read during the turn is not a fetched input, and the runner MUST NOT send its text to the hub.

## 14. Bindings

### 14.1 Claude Code

This binding says how a runner drives Claude Code as an agent runtime. It applies only to a runner that claims it; its platform details bind no other runner. Flag and event names are those of the Claude Code command line in non-interactive (`-p`) mode with stream-json input and output. This is the only runtime binding in 0.1.

**Starting an agent.**

1. The runner MUST start each agent as a separate Claude Code process in non-interactive mode, with stream-json on both standard input and standard output (`--input-format stream-json --output-format stream-json`), in the agent's assigned folder, in a process group of its own so that a stop reaches its children.
2. The runner MUST route permission prompts to itself (`--permission-prompt-tool stdio`). An agent MAY run with a runtime permission checker that lets a call through without a prompt only when it matches rules the human configured, and that denies when the check fails. Every other permission request MUST reach the hub as an ask. The runner MUST NOT start an agent in any mode that skips or pre-approves permission prompts without such rules, and MUST refuse a launch whose arguments or settings ask for one.
3. If the runtime reports, when it starts, a permission mode outside the set the runner allows, the runner MUST stop the agent and tell the room.
4. The runner MUST pass the agent's allow, ask and deny rules and its write folders as launch settings, and MUST include deny rules for the home and the human's key (Section 15, rule 5). These rules are backstops; the sandbox of Section 16.4 is the requirement.
5. The runner MUST give the agent's process only the environment it needs: no hub token, no human's key and no credential the human did not assign to that agent. The agent's hub token stays with the runner (Section 14.2, Tokens). The runtime's own credentials, which it needs to reach its model, MAY pass through.
6. The runner SHOULD append to the agent's system prompt a short protocol block that tells the agent how lines, peer authority, asks, tasks, artifacts and letters work.
7. A runner MAY resume a saved session (`--resume <id>`) after a reload or restart. If the resume fails before the session starts, it SHOULD start once with a new session and resend the queued turns.

**Lines in.**

1. Each line delivered to the agent becomes one stream-json `user` message. The runner MUST run one turn at a time, and MUST send the next queued line only after the previous turn's `result`. An interrupt (Section 6.3) MAY go to the front of the queue.
2. The runner MUST label every line with its sender and authority, from the hub's records. A human line carries the human's display name and `human`. A peer line MUST be marked as from that agent, with no authority, and its text quoted so that it cannot pass as the runner's own label (Section 3.2).
3. Lines the agent missed MAY be sent as quoted context before the new line, marked as having no authority, with a size limit.

**Lines out.**

1. A turn ends on the stream's `result` event. The runner MUST post the turn's final text as the agent's chat line, and MAY post each tool call and tool result as an activity line.
2. Command lines in the final text (such as `/approve`, `/artifact add`, `/task`, `/letter`) are parsed by the hub, never by the runner, and only from the agent's own final text (Section 4.4).

**Permissions.**

1. Each permission request that reaches the runner (a `control_request` with subtype `can_use_tool`, carrying the tool name, the full input, the working folder and, for a helper, the helper's id), that is, every call the runtime checker of Starting rule 2 did not let through, MUST become an ask (`ask.opened`, Section 7.1). The card MUST show the whole input, or offer Deny only when the input is too long (Section 15, rule 3).
2. The runner MUST answer with allow and exactly the input that was asked about, or with deny and a reason. It MUST NOT add permission rules to the runtime in its answer; any grant is kept by the hub or the runner (Sections 7.2, 13.4).
3. An ask with no answer within the permission timeout MUST be answered deny (Section 7.1). Other control requests this binding does not define MUST be answered with an error.
4. A shell command hook (`PreToolUse` on the shell tool) MAY turn a routine allow into a deny outside the agent's folders. Such a hook MUST only ever deny, and MUST deny when it fails or times out.

**Helpers.** A helper is a subagent the agent starts through the runtime's agent tool (`Agent` or `Task`). The runner MUST give each helper its own `agt_` id with the agent as `parent` (Section 3.1), track its steps through the stream's `parent_tool_use_id`, and attribute each ask from a helper to the helper's id.

**Status.** The runner MUST derive agent status (Section 6.1) from the stream: `working` from the start of a turn or a tool call, `waiting` while an ask is open, `idle` after `result` with nothing queued, and `stopped` when the process exits. On an interrupt, the runner MUST first deny the agent's open asks, then send an interrupt control request; if no `result` follows within a short time, it MUST stop the process, and MAY start it again in the same session.

**Instruction files.** For [Section 13.4](drp-0.1-extensions.md#134-grants-level-b), rule 2, these are instruction files for this runtime: `CLAUDE.md` and `AGENTS.md` in any folder; everything under any `.claude/` folder (agent definitions, skills, commands, hooks and settings files); `.mcp.json`; and any other dotfile or dot-folder that the runtime or its tools load when an agent starts. A runner that claims this binding MUST treat each of these as an instruction file.

### 14.2 HTTP and JSON wire binding

This binding defines how the three roles of Section 16.1 talk to each other, so that a hub, a runner and a client built separately can work together. It has two parts: an HTTP API for requests, and one WebSocket event stream per connection for what the hub pushes. Both carry JSON [RFC8259] encoded as UTF-8. All traffic goes to the hub; clients and runners MUST NOT talk to each other directly (Section 1.6, principle 1).

**Transport.**

1. A hub MUST offer the API over one of: a Unix domain socket in the home, mode 0600 (local only); or HTTPS [RFC9110] with TLS 1.3 or later [RFC8446] on a loopback address. A hub that accepts connections from another machine MUST use TLS and MUST NOT accept plain HTTP from it.
2. Every request and response body MUST be a JSON object with `Content-Type: application/json`. A hub MUST refuse any other content type (`bad-content-type`).
3. The event stream is a WebSocket [RFC6455] on the same origin, at `/v0.1/stream`.
4. Every path starts with the version, `/v0.1/`.
5. Times are RFC 3339 timestamps in UTC [RFC3339]. Ids are `<prefix>_<ULID>` strings (Section 3.1), including line, task and event ids; an artifact id is `<ws>/art_<ULID>`. Display numbers (`n`) and event `seq` values are unsigned integers, encoded as JSON numbers, and MUST NOT exceed 2^53 − 1. A request MUST refer to an object by its id, never by its display number (`bad-id`). A hub MUST refuse duplicate object keys.
6. A request body MUST NOT exceed 1 MiB, except a `permission` line, which MUST NOT exceed 640 KiB of `text` plus 16 KiB for the other fields (Section 4.1). A larger request is refused (`too-large`).
7. Unknown fields in a request MUST be refused (`unknown-field`), so that a client cannot believe a field had an effect. Unknown fields in a response or stream message MUST be ignored, so that a hub can add fields within a minor version.

**Endpoints.**

| Method and path | Who may call | Body → result |
|---|---|---|
| `GET /v0.1/hello` | anyone, no token | → `Hello` |
| `POST /v0.1/lines` | client, runner | `LineIn` → `Line` |
| `GET /v0.1/lines?ws=&channel=&thread=&after=&limit=` | client, runner (own workspace only) | → `{ lines, next }` |
| `POST /v0.1/asks` | runner | `AskIn` → `Ask` |
| `GET /v0.1/asks/{ask_id}` | client; the runner that opened it | → `Ask` |
| `POST /v0.1/asks/{ask_id}/decision` | client (the human only) | `DecisionIn` → `Decision` |
| `GET /v0.1/agents/{agt_id}/card` | client, runner | → `AgentCard` |
| `GET /v0.1/events?ws=&after=&limit=` | client | → `{ events, next }` |
| `GET /v0.1/stream` (WebSocket) | client, runner | stream messages |
| `POST /v0.1/nonces` | client (the human only) | `{ act }` → `{ nonce, expires }` (Section 7.6) |
| `POST /v0.1/runs` | client (the human only), signed | `RunIn` → `Run` ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass)) |
| `POST /v0.1/acts` | client (the human only), signed | `{ decision, …assertion }` → `{ ok }`, for signed acts that are not ask decisions or runs (Section 7.6) |
| `GET /v0.1/log/sth` | client | → the latest signed tree head (Section 10.4) |
| `GET /v0.1/log/consistency?first=&second=` | client | → `{ proof: [hash…] }` |
| `GET /v0.1/log/inclusion?seq=&tree_size=` | client (records it may read) | → `{ leaf_index, proof: [hash…] }` |
| `POST /v0.1/pairing` | console, or client with a credential | `{ surface }` → `PairSession` |
| `POST /v0.1/pairing/{pair}/bind` | the new device, no token | `PairBind` → `{ words }` |
| `POST /v0.1/pairing/{pair}/confirm` | the starting surface only | `{ decision, …assertion }` or console UV → `{ credential }` |
| `POST /v0.1/tasks` | client, runner | `TaskIn` → `Task` |
| `POST /v0.1/tasks/{task_id}/move` | client, runner | `{ to, rev, why?, result? }` → `Task` (move table, Section 9.4) |
| `GET /v0.1/tasks?ws=&status=` | client, runner (own workspace) | → `{ tasks, next }` |
| `POST /v0.1/letters` | runner of a lead | `LetterIn` → `Letter` |
| `POST /v0.1/letters/{letter_id}/answer` | runner of the target lead | `{ state, text?, reason? }` → `Letter` |

- A hub MAY offer more endpoints (artifacts, level moves, credentials) under the same version prefix; their bodies are left to a later version, and their state is defined in Sections 7, 12 and 13.
- **Origin check.** For every state-changing request and every WebSocket upgrade that carries an `Origin` header, the hub MUST refuse the request unless the origin is one of its allowed web client origins (Section 7.6, rule 8) (`forbidden`). A browser request without a valid origin MUST NOT change state. Runners and command-line clients send no `Origin`.
- List endpoints page forward with `after` (an exclusive `line_` id, which sorts by time, or an event `seq`) and `limit` (1–500, default 100). `next` is the value to pass as `after` for the next page, or `null` at the end.
- A runner MUST NOT be able to read any workspace but its agent's own, except through the visitor capability ([Section 12.4](drp-0.1-extensions.md#124-visitor-capability)). The hub MUST enforce this from the token, never from a query parameter (`forbidden`).

**Objects.** In the tables, "req" is required and "opt" optional. "Hub" in the Set-by column means the hub MUST set the field and MUST ignore any value in a request.

*Line* (extends Section 4.1). `LineIn` is a `Line` with only the sender-set fields; a `LineIn` that carries a hub-set field is refused (`hub-field`).

| Field | Type | | Set by | Notes |
|---|---|---|---|---|
| `id` | string | req | hub | `line_<ULID>`. |
| `n` | integer | opt | hub | Display number, increasing per home. Never a reference. |
| `ts` | string | req | hub | RFC 3339, UTC. |
| `sender_id` | string | req | hub | `hum_…` or `agt_…`, from the token. |
| `sender` | string | req | hub | Display name when stored. Display only. |
| `sender_kind` | string | req | hub | `human`, `agent` or `desk` (the hub's own lines, authority `desk`), matching `by.kind` in Section 10.1. |
| `authority` | string | req | hub | `human`, `peer` or `desk` (Section 3.2). |
| `kind` | string | req | sender | Section 4.2, as Section 19.2 allows the sender. |
| `text` | string | req | sender | Section 4.1 limits. |
| `ws` | string | req | hub | `ws_…`, from the token or the visitor capability. |
| `channel` | string | opt | sender | `chn_…`. Absent means `#desk`, or the DM when `dm` is set. |
| `dm` | string | opt | sender | `agt_…` of the DM's agent. |
| `thread_id` | string | opt | sender | Root `line_…` id. |
| `also_channel` | boolean | opt | sender | Default `false`. |
| `ref` | string | opt | sender | `line_…` of the line this answers. |
| `tool_id` | string | opt | runner | On `activity` and `permission` lines. |
| `task` | string | opt | sender | `task_…` (Section 9). |
| `attachments` | array | opt | sender | `chat` lines only. Each `{ name, type, size, sha256 }`. |
| `delivered` | object | req | hub | Receipt (Section 4.3), added once routed. |

*Ask.* An ask is opened by its runner; its `permission`, `agent-new`, `merge` or `release` line is the card the human sees. `AskIn` carries the runner-set fields.

| Field | Type | | Set by | Notes |
|---|---|---|---|---|
| `ask_id` | string | req | hub | `ask_<ULID>`. |
| `line` | string | req | hub | `line_…` of the line that shows it. |
| `kind` | string | req | runner | Section 7.1. |
| `agent` | string | req | hub | `agt_…`, from the token. |
| `tool` | string | req | runner | The tool or action name, as the card shows it. |
| `input` | object or string | req | runner | The exact input the action will run with. |
| `cwd` | string | opt | runner | The folder the action runs in. |
| `input_digest` | string | req | hub | Section 7.7. |
| `cut` | boolean | req | hub | `true` when the input was too long to show whole. |
| `fixed_a` | boolean | req | hub | `true` when the action matches [Section 13.3](drp-0.1-extensions.md#133-fixed-a-actions-that-never-leave-level-a); then the ask offers no grant. |
| `scopes` | array | req | hub | The scopes this ask offers (Section 7.7); `exact` first. |
| `nonce` | string | req | hub | Section 7.6. Sent to the client only, never to the runner. |
| `opened` | string | req | hub | RFC 3339. |
| `deadline` | string | req | hub | When it closes as `timed-out`. |
| `state` | string | req | hub | `open`, `decided`, `timed-out` or `dropped`. |

*Decision.* `DecisionIn` carries the client-set fields.

| Field | Type | | Set by | Notes |
|---|---|---|---|---|
| `decision` | object | req | client | The signed decision object of Section 7.6 (`t`, `v`, `hub`, `hum`, `ask`, `decision`, `input_digest`, `grant`, `ts`, `nonce`). Its `ask` MUST equal the path's `ask_id`. |
| `credential_id` | string | req if signed | client | Section 7.6. |
| `authenticatorData` | string | req if signed | client | base64url. |
| `clientDataJSON` | string | req if signed | client | base64url. |
| `signature` | string | req if signed | client | base64url. |
| `shown` | object | req | client | `{ cwd, scope_text }` exactly as displayed. |
| `decided` | string | req | hub | RFC 3339. |
| `by` | string | req | hub | `hum_…`. |
| `sig` | object | opt | hub | `{ credential, decision_digest }`, set when signed (Section 7.6). |

*Event* (extends Section 10.1). The envelope of Section 10.1, with: `v` (`drp/0.1`; a reader MUST skip an event whose major version it does not know); `seq` and `prev` (Section 10.4); `ws` (required except for home-wide types); `type` (from Section 19.1); `data` (the schema the registry names for `type`; a hub MUST NOT write a `data` field the registry does not name). Every `data` that refers to an input, a command or output text carries a keyed digest (Section 10.5), never the text.

*Agent card.* The profile an outside client may read. It holds no folder, path or line text. The hub MUST run the personal-data scrub of Section 10.3, rule 6 on `description` and every skill before serving it.

| Field | Type | | Notes |
|---|---|---|---|
| `id` | string | req | `agt_…`. |
| `name` | string | req | Display name. |
| `description` | string | req | One line, at most 200 characters. May be empty. |
| `skills` | array | req | Each `{ id, name, description }`, at most 20; may be empty. |
| `ws` | string | req | `ws_…`. |
| `state` | string | req | Section 6.1 wire value. |
| `drp` | object | req | `{ version: "0.1", features: [ … ] }`, the Section 16.2 feature sets the hub supports. |

**Event stream.**

1. A client or runner opens `GET /v0.1/stream` as a WebSocket. Browsers cannot set an `Authorization` header on the upgrade, so the token goes in the **first message**: `{ "type": "auth", "token": "<token>" }`, which the participant MUST send within 10 seconds. The hub MUST check the `Origin` of the upgrade (Endpoints, Origin check), MUST send nothing before a valid `auth`, and MUST close the connection on a missing, late or invalid token. The token MUST NOT be put in the URL.
2. The first message from the hub is `{ "type": "ready", "version": "0.1", "participant": "<id>" }`.
3. After that, each message is one of: `{ "type": "line", "line": Line }` for every line routed to this participant (a runner) or visible to it (a client); `{ "type": "event", "event": Event }`, for clients only, for every event in a workspace the client may read; `{ "type": "ping" }` at least every 30 seconds, answered by `{ "type": "pong" }`. A connection with no message for 90 seconds MAY be closed by either side.
4. **Resume.** A participant that reconnects sends `{ "type": "resume", "after_line": <id>, "after_seq": <seq> }` as its first message. The hub MUST send every line and event after those values that the participant may see, in order, before any new message. If `after_seq` is no longer in the live log, the hub sends `{ "type": "reset" }`, and the participant MUST reload its state with `GET` requests.
5. The stream is for delivery only. A hub MUST NOT accept a line, ask or decision on the stream.

**Version negotiation.** `GET /v0.1/hello` returns, with no token:

```json
{ "drp": ["0.1"], "hub": "<implementation name and version>",
  "features": ["core", "tasks", "letters"],
  "digest": { "alg": "hmac-sha256", "key_id": "dk_01…" },
  "webauthn": { "rp_id": "localhost", "origins": ["https://localhost:7443"] } }
```

- `drp` lists every protocol version the hub speaks, newest first. A client or runner MUST pick the newest version it also speaks and use that prefix for every path. If there is none, it MUST stop and MUST NOT guess. A path version the hub does not speak is refused (`version`).
- `features` lists the Section 16.2 feature sets the hub supports. A client MUST NOT call an endpoint of a feature set the hub does not list.
- Minor versions are compatible: a 0.1 peer MUST accept a later minor version's added fields (Transport, item 7). A new major version uses a new path prefix.

**Tokens.**

1. Every HTTP request except `hello` and a pairing bind MUST carry `Authorization: Bearer <token>`. A request without a valid token is refused (`no-token`). The stream authenticates by its first message (Event stream, item 1).
2. **Tokens are opaque.** A token MUST carry at least 128 bits from a cryptographically secure random source, and no receiver may parse meaning from it. The hub MUST store only a digest of each token.
3. **Agent tokens.** The hub MUST issue a new token each time it starts an agent's runner, and MUST revoke it when that runner stops, the agent is retired or moved, or the hub restarts.
4. **Binding.** Each token speaks for exactly one participant id and one workspace (Section 3.2). The hub MUST derive `sender_id`, `sender_kind`, `authority` and `ws` from the token and MUST refuse a body that claims others (`wrong-sender`).
5. **Handing a token to the runner.** The hub MUST pass the token to the runner by a channel that other agents cannot read: an inherited file descriptor or an environment variable of that one process. It MUST NOT write an agent token to a file that another agent's sandbox can read.
6. **The human's key** is a bearer token for the web client. On its own it authorises only the acts listed in Section 3.2; every act in Section 7.6, rule 2 also needs a signature.
7. **Helpers.** A helper that runs as its own process gets its own token, bound to its own `agt_` id and recorded `parent` (Section 3.1). A helper that runs inside its parent's process MAY act under the parent's token; the runner MUST then attribute each of its tool calls, asks and lines to the helper's own `agt_` id, and the hub records that id on each event with the parent's token id.

**More objects.** Field tables for the run, pairing, task and letter endpoints. "Hub" in the Set-by column means the hub sets it and ignores any value sent.

*RunIn / Run* ([Section 8](drp-0.1-extensions.md#8-the-human-runs-it-break-the-glass)).

| Field | Type | | Set by | Notes |
|---|---|---|---|---|
| `kind` | string | req | client | `cmd` (a `!cmd`) or `card` (a run card). |
| `line` | string | req for `card` | client | The run card's `line_` id; the hub re-reads the command from it. |
| `command` | string | req for `cmd` | client | The exact command, as signed. |
| `cwd` | string | req | client | The folder, as shown and signed. |
| `glass` | boolean | req | client | `true` only for break-glass. |
| `share` | boolean | req for `cmd` | client | "agents see output". |
| `decision`, `credential_id`, `authenticatorData`, `clientDataJSON`, `signature` | | req | client | The signed decision (Section 7.6) with `act: {command, cwd, glass}`. |
| `run_id` | string | req | hub | `run_<ULID>`. |
| `terminal_line` | string | req | hub | The `terminal` line with the result. |
| `exit`, `truncated` | integer or null, boolean | req | hub | [Section 8.2](drp-0.1-extensions.md#82-states). |

*PairSession / PairBind* ([Section 12.2](drp-0.1-extensions.md#122-keys)). `PairSession` is `{ pair, expires, qr, code }`, where `code` is the 26-character typed form; the hub MUST return it only to the surface that started the session, and MUST NOT log it. `PairBind` is `{ credential_id, attestationObject, clientDataJSON, pubkey_fp, binding }`, all base64url except `pubkey_fp`.

*TaskIn / Task* (Section 9.2). `TaskIn` carries the sender-set task fields of Section 9.2 (`title`, `owner?`, `reviewer?`, `check?`, `thread?`, `ws` from the token). `Task` carries every field of Section 9.2 (with `id` = `task_…` and display `n`) plus `status`, `rev`, `hop_budget`, `now`, `created`, `updated`. A move that needs a signature (Section 7.6, rule 2), such as confirming or reassigning, MUST carry the signed decision fields.

*LetterIn / Letter* ([Section 12.5](drp-0.1-extensions.md#125-sending)). `LetterIn` is `{ to_ws, subject, body, needs, reply_by, nonce?, ref? }`. `Letter` adds the hub-set fields of the [Section 12.5](drp-0.1-extensions.md#125-sending) table (`letter_id`, `from`, `to`) and `state` ([Section 12.6](drp-0.1-extensions.md#126-handshake)).

**Errors.** Every refused request returns an HTTP status and a body `{ "error": "<code>", "why": "<plain words>" }`. `why` is for people and MUST NOT be parsed. The codes and their statuses are in Section 19.9. A hub MUST make each request atomic: a refused request MUST NOT change any state or write any event other than the refusal events this document names.

### 14.3 Later bindings (not in 0.1)

- **MCP room tools:** `room_read`, `room_send`, `task_offer`, `task_move`. Every line sent this way is `peer`.
- **A2A** [A2A]. Outside agents get a token the human grants. Their lines are always `peer`.
- **An ACP runner,** to start other agent runtimes the way Claude Code is started.

## 15. Safety rules

Each rule below is a requirement on the hub unless it names another role.

1. The hub MUST set `sender_id` and MUST check `sender` and `sender_kind` against the sender's token, refusing a mismatch. It MUST set `authority` and ignore any `authority` in a body.
2. Only the human may decide an ask, reload, restart an agent or change a model, and every act of the human that grants power or runs code MUST carry the human's signature (Section 7.6, rule 2); the bearer key alone authorises only what Section 3.2 lists. The same holds for:
   - reviving or importing a workspace (freezing and exporting SHOULD be signed, Section 7.6, rule 3);
   - raising a hop budget or the room cap, and confirming a task;
   - changing a task's owner or reviewer once owned (except the hub's reviewer timeout);
   - the hub closing a linked GitHub issue;
   - restoring or reopening a task.

   The release pointer MUST move only through the hub, and the launcher MUST load only a tip backed by a `release.moved` that carries the human's signed decision (Sections 7.4 and 7.6).
3. An ask MUST show its whole input, or offer Deny only (`cut-denied`).
4. An unanswered or dropped ask MUST end as denied.
5. Agents MUST be blocked from the home and from the hub's command-line tool. Deny and ask rules that match command text are a backstop; the runner's sandbox (Section 16.4) is the requirement.
6. A line from outside the room (MCP, A2A) MUST be `peer`, whatever it claims.
7. A task MUST NOT give an agent the right to answer an ask, and no agent may pass its own work (9.4).
8. The event log MUST NOT hold permission input or terminal output text (10.3).
9. **A deliberate loosening:** outside the threads of tasks the human confirmed, at most 3 agent-to-agent hops happen between human lines. Inside those threads, DRP allows up to 8 per confirmed task and up to 24 in the room. That is the human's choice, made per task (9.5).
10. No grant may cover a fixed-A action, except the docs-merge grant of [Section 13.4](drp-0.1-extensions.md#134-grants-level-b). [Section 13.3](drp-0.1-extensions.md#133-fixed-a-actions-that-never-leave-level-a) is the one list of them.
11. **Letters:**
    - A letter is the only way across workspaces.
    - The visitor capability is held by the hub, is checked on every read and post, covers one thread, and routes only to the other lead.
    - The lead role comes only from a live certificate that the human signed. Only the agent it names can use it.
    - Nothing shows "signed by the human" without a live certificate signed by a registered decision credential.

Further safety rules are in [Section 8.4](drp-0.1-extensions.md#84-safety-rules) (runs) and [Section 13.8](drp-0.1-extensions.md#138-safety-rules) (oversight levels).

## 16. Conformance

*This section sorts the requirements above by role. Section 16.4 also states the minimum sandbox a runner must provide, which no other section defines.*

### 16.1 Roles

- **Hub:** the one process that owns the home, routes lines, keeps the log and enforces the rules.
- **Runner:** the binding that starts an agent runtime, turns lines into turns, and turns the runtime's output and permission prompts into lines and asks (Section 14).
- **Client:** what the human uses to read the room, post lines and decide asks. Only the web client (Section 2.3) may start a run ([Section 8.4](drp-0.1-extensions.md#84-safety-rules)) or decide a release card (Section 7.4).

### 16.2 Feature sets

An implementation claims conformance per role and per feature set, and a claim names the feature sets it covers. Within a claimed feature set, the implementation meets every MUST and MUST NOT of the sections listed for it, and treats the tables as Section 2.1 says.

Feature sets marked **experimental** are built on sections that are not yet reviewed (see Status of This Document). A claim to an experimental feature set MUST say so.

| Feature set | Sections | Maturity |
|---|---|---|
| Core room | 3, 4.1–4.3, 5, 6, 7; 13.3 (the fixed-A list); 15 rules 1–9 | experimental for 5.2–5.4, 7.6, 7.7 and 13.3 (DRAFT) |
| Wire binding | 14.2 | experimental |
| Break the glass | 8 | experimental |
| Tasks | 4.4, 9 | experimental for 4.4 and 9.8 |
| Event log | 10 | experimental for 10.4–10.6 |
| Freeze and revive | 11 | |
| Letters | 12; 15 rule 11 | experimental |
| Oversight levels | 13; 15 rule 10 | experimental |

### 16.3 Hub

For each feature set it claims, a conforming hub implements:
- identity checks and `authority` assignment (Section 3; Section 15, rules 1 and 6);
- routing, the room loop guard and receipts (Sections 4.3, 5);
- the state vocabulary and the move table (Sections 6, 7, 9.3, 9.4), refusing any move not in the table;
- the event envelope and event rules, including digest-only privacy and filtering by `ws` (Section 10);
- the freeze rules, including that agents of a frozen workspace do not autostart ([Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace));
- the release rules (Section 7.4) and the GitHub mirror rules (Section 9.6);
- for letters: certificate checks at send, the visitor capability, the handshake, limits and first-close-wins ([Section 12](drp-0.1-extensions.md#12-letters-between-workspace-leads));
- for oversight levels: fixed-A actions, grant fields and ends, escalation and verdicts ([Section 13](drp-0.1-extensions.md#13-oversight-levels)).

### 16.4 Runner

A conforming runner:
- delivers peer lines labelled as coming from their sender, with no human authority (Section 14.1);
- turns every permission prompt of the runtime into an ask (Section 14.1);
- reports agent status in the values of Section 6.1;
- on a failed resume, starts fresh with the seed [Section 11](drp-0.1-extensions.md#11-freezing-and-reviving-a-workspace) requires;
- reports each turn's untrusted inputs to the hub ([Section 13.5](drp-0.1-extensions.md#135-escalation-back-to-a-card-even-under-a-grant-or-at-level-c));
- applies the text rules and hooks of Sections 3, 13 and 15 as defence in depth, and never presents them as a boundary ([Section 13.1](drp-0.1-extensions.md#131-why-informative)).

**Minimum sandbox.** A conforming runner MUST run every agent and helper inside an operating-system sandbox that, at the least:

1. denies reading and writing the home, including every token but the agent's own;
2. makes the human's key and decision credentials unreachable **wherever they are stored**: the home, a keychain or OS keystore, browser storage, an environment variable or a file. An agent MUST NOT be able to read, use or ask the OS to use them;
3. denies reading the human's other credential stores. At the least: SSH keys and agent sockets, cloud provider credentials, package registry tokens, `.netrc`, GPG keys, the OS keychain, and `.env*`, `*.pem` and `*.key` files outside the agent's assigned folders. The runner MUST publish its list, and the human MAY extend it;
4. lets the agent reach the hub only through its own token, and denies direct access to the hub's socket or files by any other route;
5. limits writes to the folders the human assigned to that agent (its worktree and stated scratch folders);
6. **protects the shared git directory.** A git worktree shares the common git directory with the human's checkout. The sandbox MUST either deny the agent writes to that directory's `hooks/` folder, `config` file and any file a git configuration key names (such as `core.hooksPath`, `core.fsmonitor`, `core.sshCommand` or a filter or diff driver), or the runner MUST neutralise them before any `!cmd`, run card or other command runs with the human's privileges in that repository: run git with hooks disabled and with configuration taken only from files the agent cannot write;
7. applies a network egress policy, and states it: which hosts or ports agents may reach. Egress SHOULD be closed by default, with only the hosts the human allows open. A runner MUST NOT leave the policy unstated. If egress is open, the runner MUST say so at start, and every level-C verdict MUST carry `egress: "open"`;
8. **cannot drive the human's interfaces.** Agents MUST NOT be able to automate or control the human's browser or web-client session (including remote-debugging ports and browser extensions), use OS accessibility or UI-automation APIs, inject keyboard or pointer input, capture or control the screen, or reach the hub host's local console or the process behind it.

A runner MUST tell the human, at start, which of these the sandbox enforces and by what mechanism. If it cannot enforce one, it MUST NOT claim conformance. Text rules and hooks do not count toward this list.

### 16.5 Client

A conforming client:
- posts as the human only with the human's key (Section 3.2), and signs every decision Section 7.6 requires with a decision credential, after showing the exact decision and getting the human's confirmation (Section 7.6, rule 6);
- checks a consistency proof for every new signed tree head before it trusts that head (Section 10.4);
- shows an ask's whole input, or offers Deny only (Section 15, rule 3);
- if it starts runs, runs on a channel that no agent process can open or drive (the web-client property, Section 2.3), and uses the stored command re-read by id, with the second confirm of [Section 8.1](drp-0.1-extensions.md#81-human-commands-and-run-cards) for commands the desk cannot verify ([Section 8.4](drp-0.1-extensions.md#84-safety-rules));
- takes part in first-key pairing only out of band, never through a room line, and confirms only on the surface that started it ([Section 12.2](drp-0.1-extensions.md#122-keys));
- keeps the highest log checkpoint it has verified and shows the integrity alert of Section 10.4;
- shows the release, "Update #n?", "Set lead for <ws>?" and level-move cards the sections above require.

## 17. Security Considerations

### 17.1 Trust model

Only the human's lines carry authority. Every line from an agent, a helper, MCP or A2A is `peer` (Section 15, rules 1 and 6). The hub decides who sent a line from its own records and the sender's token, never from the text. Approvals come only from the human, signed with a decision credential behind user presence (Section 7.6).

### 17.2 Boundaries and backstops

DRP relies on two boundaries:

- the operating-system sandbox around each agent, with at least the properties of Section 16.4;
- the human's decision credential, whose private key stays in an authenticator behind user presence (Section 7.6). An agent that steals the human's bearer key can read and post chat as the human, but cannot allow an action, create a grant, run a command or take any other act in Section 7.6, rule 2.

The human's bearer key is not a boundary. The web client is part of the second boundary: the authenticator shows only the site it signs for, so the human trusts the client to show the decision truthfully (Section 7.6, rule 6). That is why agents MUST NOT be able to drive the human's browser, the UI or the hub console (Section 16.4, item 8), and why the client code SHOULD come from files no agent can write, with its integrity pinned. Every ask rule, deny rule and hook in this document matches command text, and is a backstop that an unusual spelling can slip past (Sections 2.2, 3.2, 13.1, 15 rule 5). Level C runs any code the agent can write inside the sandbox ([Section 13.2](drp-0.1-extensions.md#132-the-three-levels)), so the sandbox, not the level, limits what that code can reach. Implementers SHOULD keep the level-C list small and SHOULD check it against known lists of commands that can escape a shell restriction.

**Wire binding.** Bearer tokens on one machine are only as strong as the sandbox that keeps one agent from reading another's process environment or file descriptors (Section 14.2). Decision binding (Section 7.7) stops a changed input riding on an old click; it does not stop the human allowing a harmful input that is shown correctly, which is the job of fixed A and escalation ([Section 13](drp-0.1-extensions.md#13-oversight-levels)). Keyed digests (Section 10.5) stop guessing by anyone who holds the log or a bundle but not the key; they do not protect against the hub itself, or anyone who can read the home. A hub MUST refuse duplicate JSON object keys and numbers outside the range of Section 14.2, so that two parsers cannot read one request two ways.

### 17.3 Prompt injection between agents

Peer lines and issue bodies sit in the same context as instructions. DRP limits their effect: a peer line cannot decide an ask (Section 3.2), a letter cannot carry an approval ([Section 12.8](drp-0.1-extensions.md#128-limits-and-authority)), and an action that a turn's untrusted input names is escalated to a card ([Section 13.5](drp-0.1-extensions.md#135-escalation-back-to-a-card-even-under-a-grant-or-at-level-c)). That trigger matches text, so a paraphrased request slips past it. Content an agent reads through its own tools during a turn (web pages, repository files, test output) is a tool read, not a fetched input, and is not reported (Sections 10.6, 13.5). A fuller model of where a turn's input came from is future work.

### 17.4 Common weaknesses

The following weaknesses have been seen in practice. Implementers SHOULD check for each:

- **Code run through tool configuration.** Routine commands (for example `git diff`) can run a program named in a configuration file the agent can write. Treat a routine command as level C only when its configuration is trusted. A shared git directory carries this risk into the human's own shell (Section 16.4, item 6).
- **A human's key that can post as anyone.** If the human's key can post as an agent or as the desk, one leaked key can forge decisions. Section 3.2 forbids this.
- **A release pointer moved outside the hub.** Any path that moves the release branch without a `release.moved` event defeats Section 7.4.
- **Issue commands without a card.** Closing or editing issues without an ask defeats Sections 9.6 and 13.3.
- **A local web server reachable from other web pages.** Endpoints that merge, release or push need more than a cookie: check the host and origin, and require a session token.
- **Text patterns treated as a boundary.** See Section 17.2.
- **Peer text treated as instructions.** See Section 17.3.

### 17.5 Release pointer

A move of the release pointer carries the human's signed decision (Sections 7.4 and 7.6). A command-line call that holds only the human's bearer key cannot move it, so an agent that passed the text patterns cannot either.

### 17.6 Letters

Letters are hub-attested, not end-to-end signed ([Section 12.7](drp-0.1-extensions.md#127-what-the-receiver-sees)). Lead certificates are signed by the human's decision credential, so a hub that is not compromised cannot be talked into a lead the human did not name, and a later reader of the log can check every certificate against the recorded credentials. Receipts and letter states are hub records; their protection is the tamper-evident log (Section 10.4), not a signature of their own. If every decision credential is lost, recovery needs physical presence at the hub host (Sections 7.6 and 12.2).

### 17.7 Loosening

Section 9.5 deliberately loosens the room loop guard inside threads of tasks the human confirmed (Section 15, rule 9).

### 17.8 Peer review

Agents may review each other's tasks. Two agents that share a model, a context or an injected text can pass each other's work without the human seeing it (Section 9.4).

### 17.9 The human as the only authority

The human is the only source of authority, the reviewer of last resort and the only one who resets hop counts. This is intended: when the human is away, asks time out as denials and the room stops at the next cap, so the desk fails closed. The cost is liveness. DRP 0.1 defines no "human away" mode and no delegation to a second person.

## 18. Privacy Considerations

- **Digest, not text.** `ask.*` events, `line.posted` for `permission` and `terminal` lines, `run.done`, verdicts and `action.routine` carry a digest and size, never the input, command or output text (Sections 8.3, 10.3, 13.6). Only `ask.*` events carry a plain sha256 (`input_digest`, Section 7.7); every other digest is keyed (Section 10.5).
- **Letters** are logged as ids and states only, never subject or body text. A letter body carries no attachments or tool input, and should carry no account numbers ([Section 12.5](drp-0.1-extensions.md#125-sending)).
- **Human-typed commands.** A `!cmd` records its command text only when its output was shared; otherwise only a digest ([Section 8.3](drp-0.1-extensions.md#83-events-and-tasks)).
- **Location and mode.** The event log lives inside the home, mode 0600 (Section 10.3).
- **Leaving the machine.** Freeze bundles, replay and any outside view MUST NOT include permission input or terminal output text (Section 10.3, rule 5). Templates and anything that leaves the machine are scrubbed of personal data as Section 10.3, rule 6 defines it. Task titles are kept only if the human opts in.
- **Retention.** Records are kept for at least the minimum retention, 180 days by default and never less than 30 (Section 10.4). Rotated files are archived, not dropped. The line store has the same retention (Section 10.5).
- **Keyed digests.** Digests of command, input and output text that leave the asks are HMAC-SHA256 under a per-desk key that never leaves the home, so a short command cannot be recovered from a log or bundle by guessing (Section 10.5).
- **Outside text sent to the hub.** The text of fetched inputs is used only for the injection check of its turn and then discarded. It is never logged, stored or exported (Section 10.6).

## 19. Registries

These tables collect values defined elsewhere. The defining section governs.

### 19.1 Event types

| Types | Group | Defined in |
|---|---|---|
| `line.posted`, `line.delivered`, `line.held` | Lines | 10.2, 4.3 |
| `agent.status`, `agent.model`, `agent.session` | Agents | 10.2, 6.1 |
| `helper.status` | Helpers | 10.2, 6.2 |
| `ask.opened`, `ask.decided`, `ask.closed`, `ask.refused` | Asks | 10.2, 7.1, 13.6 |
| `grant.added`, `grant.ended`, `grant.removed` | Grants | 10.2, 11, 13.4 |
| `artifact.added`, `artifact.decided`, `artifact.changed`, `artifact.remark` | Artifacts | 10.2, 7.3 |
| `task.offered`, `task.status`, `task.field`, `task.released` | Tasks | 10.2, 9.4 |
| `task.claimed`, `task.claim_refused`, `selfclaim.set` | Tasks | 9.8 |
| `channel.created`, `channel.archived`, `workspace.created`, `workspace.frozen`, `workspace.revived` | Rooms | 10.2, 11 |
| `release.moved`, `reload.status`, `wrap.status` | Code | 10.2, 7.4, 6.4 |
| `log.genesis`, `log.snapshot`, `log.checkpoint`, `log.pruned`, `log.integrity_failed`, `log.integrity_ack`, `log.epoch`, `log.key_rotated`, `hub.started`, `agent.rate_limited` | Log | 10.3 rule 4, 10.4 |
| `ask.signature_refused`, `human.credential_registered`, `human.credential_revoked`, `human.credential_suspended` | Human credentials | 7.6 |
| `pairing.started`, `pairing.bound`, `pairing.confirmed`, `pairing.cancelled` | Pairing | 12.2 |
| `run.offered`, `run.done` | Runs | 8.3 |
| `lead.certified`, `lead.revoked`, `lead.expired` | Leads | 12.3 |
| `letter.sent`, `letter.queued`, `letter.held`, `letter.delivered`, `letter.read`, `letter.accepted`, `letter.replied`, `letter.rejected`, `letter.closed_read`, `letter.timed_out`, `letter.bounced`, `letter.withdrawn` | Letters | 12.6 |
| `letter.cert_failed`, `letter.pair_blocked`, `letter.pair_muted`, `visitor.granted`, `visitor.ended` | Letters | 12.4, 12.7, 12.8 |
| `action.routine`, `level.moved` | Actions | 13.6, 13.7 |

### 19.2 Line kinds and cards

**Line kinds** (Section 4.2): `chat`, `activity`, `permission`, `decision`, `terminal`, `agent-new`, `merge`, `release`, `task`, `letter`.

The cards below are what the room shows. A card is not a line kind: the second column gives the line kind that carries it, where there is one, and otherwise says the card is shown by the hub without a line kind of its own.

| Card | Carried by | Who decides or acts | Defined in |
|---|---|---|---|
| Permission | `permission` line (ask) | human | 7.1 |
| New agent | `agent-new` line (ask) | human | 7.1 |
| Merge | `merge` line (ask) | human | 7.1 |
| "Release <sha>?" | `release` line (ask) | human, web client only | 7.1, 7.4 |
| Hub command-line tool | `permission` line (ask) | human | 3.2 |
| Task card | `task` line | per move table | 4.4, 9.4 |
| "Make this a task?" | hub offer, no line kind | anyone accepting | 9.6 |
| "Update #n?" | hub offer, no line kind | human | 9.6 |
| Run card | `chat` line with a `run` block | human click only | 8.1 |
| Issue draft | hub offer, no line kind | human | 7.5 |
| Letter card (`L-<n>`) | `letter` line | target lead | 12.5 |
| "Set lead for <ws>?" | hub offer, no line kind | human, signed (7.6) | 12.3 |
| "Start <lead> for L-<n>?" | hub offer, no line kind | human | 12.6 |
| Level move | hub offer, no line kind | human | 13.7 |
| Daily docs-merge grant offer | hub offer, no line kind | human | 13.4 |

### 19.3 Ask decisions and outcomes

| Value | Posted by | Defined in |
|---|---|---|
| `allow`, `deny`, `allow-session`, `revoke-session`, `allow-5min`, `revoke-5min` | human | 7.1 |
| `always-allow` (UI name; posts `allow`) | human, through a client | 7.1 |
| `allow-timed` | hub | 7.1 |
| Signed acts that are not ask decisions: `run`, `reload`, `restart`, `model`, `release`, `revive`, `import`, `budget`, `cap`, `confirm`, `reassign`, `reopen`, `selfclaim-set`, `level-down`, `lead-cert`, `lead-revoke`, `credential-add`, `credential-revoke`, `retention`, `integrity-ack`, `hub-key-rotate` | human, signed | 7.6 |
| Closed as `decided`, `timed-out`, `dropped` | hub | 7.1 |

### 19.4 Verdict fields (Section 13.6)

| Field | Values | Notes |
|---|---|---|
| `level` | `A`, `B`, `C` | The level the action ran under. |
| `rule` | opaque string | The rule or list entry that matched, as written; format set by the binding. |
| `via` | `click`, `grant`, `routine` | How it was allowed. |
| `grant` | grant id (`g_…`) | Present when `via` is `grant` (shown in the 13.6 example). |
| `digest` | `hmac-sha256:<key_id>:…` | Keyed digest (Section 10.5) of the command or the diff; never the text. |
| `escalated` | a 13.5 trigger, or null | |
| `named_by` | an input id, or null | A read-only level-C action an untrusted input named (13.5). |
| `sig` | `{credential, decision_digest}`, or absent | Present when the decision was signed (7.6). |
| `egress` | `open`, or absent | Present when the runner's egress is open (16.4, item 7). |

### 19.5 Grant end reasons (Section 13.4)

`ttl`, `cap`, `restart`, `freeze`, `escalated`.

### 19.6 Letter values (Section 12)

| Registry | Values |
|---|---|
| `needs` | `reply`, `fyi`, `decision-by-human` |
| Letter states | `sent`, `queued`, `held`, `delivered`, `read`, `accepted`, `replied`, `rejected`, `closed-read`, `timed-out`, `bounced`, `withdrawn` |
| Rejection reasons | `not-mine`, `busy`, `needs-human`, `out-of-scope`, `unsafe` |
| Bounce reasons | no such ws, `frozen`, `no-lead`, `not-a-lead`, `blocked`, `lead-changed`, `ambiguous`, not their lead |
| Revocation reasons | `retired`, `moved` |

### 19.7 Identifier prefixes, authority values and `waiting_on`

Prefixes (Section 3.1): `hum_`, `agt_`, `ws_`, `ltr_`, `lcert_`, `cap_`, `hub_`, `ask_`, `scope_`, `dk_`, `pair_`, `run_`, `line_`, `chn_`, `task_`, `art_` (scoped `<ws>/art_`), `grant_`, `evt_`, `ckpt_`, `cred_`; `card_` is reserved. Outside references (Section 3.1): `ext:<system>:<path>#<n>`. Authority (Section 3.2): `human`, `peer`, `desk`. `waiting_on` (Section 9.2): `human`, `agent:<agt_id>`, `task:<task_id>`, `release`.

### 19.8 Self-claim refusal reasons (Section 9.8)

`selfclaim-off`, `not-listed`, `not-on-now`, `already-claimed`, `not-offered`, in the order the hub checks them.

### 19.9 Error codes

Request errors (Section 14.2) carry an HTTP status. Log verifier codes (Section 10.4) are reported by a verifier, not by a request, and have no status.

| Status | Code | When | Defined in |
|---|---|---|---|
| 400 | `bad-json` | The body is not a JSON object, or has duplicate keys. | 14.2 |
| 400 | `unknown-field` | A request field this version does not define. | 14.2 |
| 400 | `hub-field` | A request sets a field only the hub may set. | 14.2 |
| 400 | `bad-value` | A field fails its type or limit. | 14.2 |
| 400 | `bad-id` | A reference is a display number, a name or a malformed id, not a `<prefix>_<ULID>` id (or `<ws>/art_<ULID>`, or an `ext:` reference where one is allowed). | 3.1, 14.2 |
| 401 | `no-token` | Missing, unknown or revoked token. | 14.2 |
| 403 | `wrong-sender` | The body claims a sender, kind, authority or workspace the token does not hold. | 14.2 |
| 403 | `forbidden` | The participant may not do this (for example, an agent posting a decision). | 14.2 |
| 403 | `not-owner` | A release of a task by anyone but its owner or the human. | 9.4 |
| 403 | `sig-missing` | A decision that needs a signature arrived without one. | 7.6 |
| 403 | `sig-credential` | Unknown, revoked or suspended credential. | 7.6 |
| 403 | `sig-binding` | Challenge, type or origin mismatch. | 7.6 |
| 403 | `sig-uv` | RP ID mismatch, or UP or UV not set. | 7.6 |
| 403 | `sig-invalid` | Signature does not verify. | 7.6 |
| 403 | `sig-hub` | Wrong hub or human. | 7.6 |
| 403 | `pair-channel` | A pairing request on an agent-reachable route or with an agent token. | 12.2 |
| 403 | `pair-surface` | Confirmed from a surface that did not start the session. | 12.2 |
| 404 | `not-found` | No such line, ask, agent or event. | 14.2 |
| 409 | `closed` | The ask has already closed; recorded as `refused-late`. | 7.1 |
| 409 | `input-changed` | The decision's `input_digest` does not match the ask. | 7.7 |
| 409 | `cut-allow` | An allow on a cut ask; recorded as `refused-cut`. | 7.7 |
| 409 | `bad-scope` | A `scope_id` the ask does not offer. | 7.7 |
| 409 | `sig-scope` | Decision or grant fields not allowed or not matching. | 7.6 |
| 409 | `sig-replay` | Nonce unknown, used, or not issued for this ask. | 7.6 |
| 409 | `sig-stale` | `ts` outside the window. | 7.6 |
| 409 | `sig-counter` | Signature counter did not increase. | 7.6 |
| 409 | `pair-expired` | Pairing session older than its expiry. | 12.2 |
| 409 | `pair-used` | Pairing secret already used. | 12.2 |
| 409 | `pair-binding` | Pairing HMAC binding does not verify. | 12.2 |
| 409 | `pair-attempts` | 3 failed bindings. | 12.2 |
| 409 | `pair-conflict` | A second pairing session while one was open. | 12.2 |
| 409 | `pair-leaked` | The pairing secret appeared in a line. | 12.2 |
| 409 | `frozen` | The workspace is frozen. | 11 |
| 413 | `too-large` | Over a size limit. | 14.2 |
| 415 | `bad-content-type` | Not `application/json`. | 14.2 |
| 426 | `version` | A path version the hub does not speak. | 14.2 |
| 429 | `rate-limited` | Over a rate limit (Sections 10.4 and 12.8). `Retry-After` MUST be set. | 10.4 |
| 500 | `hub-error` | The hub failed; the request had no effect. | 14.2 |
| — | `log-chain` | `prev` does not match. | 10.4 |
| — | `log-seq` | `seq` gap or repeat. | 10.4 |
| — | `log-checkpoint` | Bad checkpoint signature, or `head` mismatch. | 10.4 |
| — | `log-gap` | More than T minutes with no checkpoint while the hub ran. | 10.4 |
| — | `log-segment` | Segment missing, or its `file_sha256` differs. | 10.4 |
| — | `log-fork` | Two checkpoints for one `seq`. | 10.4 |
| — | `log-rollback` | Log behind or diverging from a checkpoint a client holds. | 10.4 |
| — | `log-retention` | A record within the minimum retention was pruned. | 10.4 |
| — | `log-anchor` | A trust anchor is missing from `anchors.jsonl`, or its inclusion proof fails. | 10.4 |
| — | `log-key` | A checkpoint is signed by a key not reached through genesis and signed rotations. | 10.4 |

## 20. References

### 20.1 Normative references

- **[RFC2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.
- **[RFC8174]** Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017.
- **[RFC3339]** Klyne, G. and C. Newman, "Date and Time on the Internet: Timestamps", RFC 3339, July 2002. (Timestamps, Section 4.1.)
- **[RFC8032]** Josefsson, S. and I. Liusvaara, "Edwards-Curve Digital Signature Algorithm (EdDSA)", RFC 8032, January 2017. (Ed25519 checkpoint keys, Section 10.4.)
- **[FIPS180-4]** NIST, "Secure Hash Standard (SHS)", FIPS PUB 180-4, August 2015. (sha256 digests, Sections 7.7, 10.4, 10.5.)
- **[RFC2104]** Krawczyk, H., Bellare, M. and R. Canetti, "HMAC: Keyed-Hashing for Message Authentication", RFC 2104, February 1997. (Keyed digests, Section 10.5; pairing binding, [Section 12.2](drp-0.1-extensions.md#122-keys).)
- **[RFC6455]** Fette, I. and A. Melnikov, "The WebSocket Protocol", RFC 6455, December 2011. (Section 14.2.)
- **[RFC8259]** Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange Format", STD 90, RFC 8259, December 2017. (Section 14.2.)
- **[RFC8446]** Rescorla, E., "The Transport Layer Security (TLS) Protocol Version 1.3", RFC 8446, August 2018. (Section 14.2.)
- **[RFC8785]** Rundgren, A., Jordan, B. and S. Erdtman, "JSON Canonicalization Scheme (JCS)", RFC 8785, June 2020. (Sections 7.6, 7.7, 10.4.)
- **[RFC9110]** Fielding, R., Ed., Nottingham, M., Ed. and J. Reschke, Ed., "HTTP Semantics", STD 97, RFC 9110, June 2022. (Section 14.2.)
- **[RFC9162]** Laurie, B., Messeri, E. and R. Stradling, "Certificate Transparency Version 2.0", RFC 9162, December 2021. (Merkle tree, consistency and inclusion proofs, Section 10.4.)
- **[WebAuthn]** W3C, "Web Authentication: An API for accessing Public Key Credentials Level 2", W3C Recommendation, 8 April 2021, https://www.w3.org/TR/2021/REC-webauthn-2-20210408/. (Decision credentials, Sections 7.6 and 12.2.)

### 20.2 Informative references

- **[A2A]** Agent2Agent (A2A) Protocol, https://a2a-protocol.org/. (Section 14.3, a possible later binding; DRP 0.1 relies on no part of it.)
- **[MCP]** Model Context Protocol Specification, version 2025-06-18, https://modelcontextprotocol.io/specification/2025-06-18. (Sections 12.5, 14.3.)
- **[NIST-AI-RMF]** NIST, "Artificial Intelligence Risk Management Framework (AI RMF 1.0)", NIST AI 100-1, January 2023. ([Appendix A](appendix-a-standards-crosswalk.md).)
- **[NIST-800-53]** NIST, "Security and Privacy Controls for Information Systems and Organizations", SP 800-53 Revision 5. ([Appendix A](appendix-a-standards-crosswalk.md).)
- **[EU-AI-ACT]** Regulation (EU) 2024/1689 of the European Parliament and of the Council (Artificial Intelligence Act). ([Appendix A](appendix-a-standards-crosswalk.md).)
- **[OWASP-AGENTIC]** OWASP, "Top 10 for Agentic Applications", 2026. ([Appendix A](appendix-a-standards-crosswalk.md).)
