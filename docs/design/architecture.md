# Architecture

> **Status:** draft v0.1 — 2026-12-18
> **Scope:** the packages of Squeeze, what each owns, how they are run and built, and the boundaries the other
> design documents work within.
> **Depends on:** [vision](../vision.md).

Every statement carries one of three markers:

| Marker | Meaning |
|--------|---------|
| **[Decided]** | Agreed with the author. Can be reopened at any time, explicitly and on its own. |
| **[Proposal]** | A choice put forward by this document, to be reviewed. |
| **[Open]** | A known question without an answer yet. Listed again at the end. |

## 1. Purpose and scope

**[Decided]** **Squeeze is a Slidev addon plus a server of its own** (A1). The addon is what an author
installs; the server is where every piece of shared truth lives. Slidev's own synchronisation is left alone
and carries nothing the audience can affect.

This document fixes the shape of the whole. The detail of each part is in its own document: transport and
security, interactions, audience, storage.

## 2. Packages

**[Decided]** **The repository is a pnpm monorepo with three packages** (A2), under `packages/`. The split
keeps the client/server boundary explicit and lets the server be published without the addon's code.

| Directory | Package | Owns |
|-----------|---------|------|
| `packages/addon` | the Slidev addon | The components used in slides, the audience route, the presenter's controls, the client of the server, and the Vite plugin that embeds the server in Slidev's dev server. |
| `packages/server` | the server | Sessions, roles, the current slide, the state and rules of every interaction, storage. Usable as a library (embedded) and as a program (standalone). |
| `packages/contracts` | the contracts | The types both sides share: events, payloads, error codes, the shape of an interaction. No runtime logic beyond validation. |

**[Proposal]** **Package names** (A3): `slidev-addon-squeeze`, `@byloth/squeeze-server`,
`@byloth/squeeze-contracts`. The addon's name follows the `slidev-addon-*` form Slidev addons use.

**[Proposal]** **Dependencies point one way** (A4): the addon and the server both depend on the contracts and
never on each other, except for the addon's Vite plugin, which imports the server to embed it.

**[Proposal]** **A fourth, private workspace holds a demo deck** (A5), `playground/`: a real Slidev deck that
uses the addon. It is how the project is run during development and what the end-to-end checks drive.

## 3. Who owns what

**[Decided]** **The server is the only authority** (A6). It decides who the presenter is, which slide is
current, whether an interaction is open, and whether an answer counts. A client only asks.

| Fact | Owner | Reaches the others by |
|------|-------|-----------------------|
| The presenter's role | Server, from the secret | — |
| The current slide and click | Presenter's client reports it; the server holds it | Server pushes it to the audience |
| The state of an interaction (open, closed, results) | Server | Server pushes it to slides and audience |
| A participant's identity and answers | Server, keyed by the participant's token | — |
| Slidev's own state (drawings, presenter timer, …) | Slidev | Slidev's sync, untouched |

**[Proposal]** **The audience never navigates** (A7). The audience route shows the slide the server says is
current; it has no navigation of its own, so there is nothing to hijack on that side.

## 4. Ways to run

**[Decided]** **The same server runs embedded or standalone** (A8).

| Mode | The deck is served by | The server runs | The audience reaches it by |
|------|-----------------------|-----------------|----------------------------|
| **Local** | `slidev` (dev server) | inside the dev server, started by the addon's Vite plugin | the local network, or a tunnel |
| **Published** | a static host (`slidev build`) | on its own, wherever the author deploys it | its public address |

**[Proposal]** **The addon finds the server by configuration with a default** (A9): with nothing configured it
talks to the same origin it was served from (the local mode); a server URL in the deck's configuration points
it elsewhere (the published mode).

**[Proposal]** **A session is one run of one deck** (A10). In local mode there is exactly one, created when
the server starts. Whether a published server hosts several sessions, or several decks, is open (Q4).

## 5. Build

**[Proposal]** **The published deck is one Slidev build containing both the slides and the audience route**
(A11), deployed next to a standalone server.

**[Open]** A built site ships every slide to every phone (Q2). Whatever must stay secret until the server
reveals it, a quiz's correct answers above all, has to be taken out of the bundle at build time and given to
the server only.

## 6. What must be verified before this is fixed

These are checks to run, not choices to make. Each is a short spike whose result is recorded in `NOTES/`.

- **[Open]** Socket.IO can be attached to Slidev's dev server from an addon's Vite plugin, next to Vite's own
  HMR socket (Q1).
- **[Open]** In local mode a phone reaches Slidev's dev server, whose shared-state endpoint shows no access
  check. Either the addon's plugin can guard that endpoint, or the audience must be served a build even
  locally (Q3).
- **[Open]** How heavy the Slidev application is on a phone when it only renders the audience route (Q5).

## 7. Open questions

- **Q1** Can Socket.IO share Slidev's dev server? Blocks A8 in its local mode.
- **Q2** How are secrets kept out of a built deck? Blocks quizzes, not the first milestone.
- **Q3** How is Slidev's state endpoint protected from the audience in local mode? Blocks the security design.
- **Q4** Does a published server host one session or many? Blocks the session model and storage layout.
- **Q5** Is the audience route light enough on a phone? If not, A11 and the "route of the deck" choice are
  reopened.

## 8. Decisions

| Id | Decision | Section |
|----|----------|---------|
| A1 | Squeeze is a Slidev addon plus a server of its own | §1 |
| A2 | pnpm monorepo with three packages | §2 |
| A6 | The server is the only authority | §3 |
| A8 | The same server runs embedded or standalone | §4 |

Proposals awaiting review: A3, A4, A5, A7, A9, A10, A11.
