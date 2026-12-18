# 00 — Project: notes

Journal of the decisions that cut across areas: scope, stack, working agreements. Append at the end; never
edit an entry. To correct one, add a new entry that refers to it.

## 2026-12-18 — Squeeze is the product; `crowley` and `aziraphale` are not continued

- **Was:** two starting points. `aziraphale` (TypeScript, in the old `Byloth/squeeze` repository) and `crowley`
  (Python on Django Channels, branch `feature/crowley` of the Do You Dare backend): a pair of libraries giving
  request/response (`prayAndWait`, a `Promise` resolved by an `:ack` or rejected by a `:nack`) and
  fire-and-forget messages on one WebSocket, with rooms. Squeeze was to be built on them.
- **Now:** only Squeeze is built, in TypeScript. No general-purpose transport library is written or published.
- **Why:** the author's criterion was the developer experience: continue only if existing libraries are harder
  to use than awaiting a `Promise`. They are not: Socket.IO (`emitWithAck`), Colyseus (`room.request`) and
  SignalR (`invoke`) offer the same one-line call, and JSON-RPC 2.0 defines the same id / no-id protocol. The
  idea was sound, not new.
- **Decided by:** the author, in session.
- **Considered:** a published library with a written protocol and two server implementations (TypeScript and
  Python); rejected with the library itself. A "core plus connectors" split (`crowley-django`, …); the same.
- **Kept from the old design:** application errors reject the caller's `Promise` with a typed error carrying
  a code (the old `:nack`). Socket.IO rejects only on timeout, so Squeeze adds this as a thin internal layer.
- **Found in the old code, for the record:** rooms were held in process memory while messages went through
  Redis, so the Django Channels layer gave little beyond the transport; requests could only go from client to
  server; the code was a prototype with open bugs, not something to port.

## 2026-12-18 — Socket.IO is the transport

- **Now:** client and server talk through Socket.IO.
- **Why:** it brings reconnection, rooms and a long-polling fallback for networks that block WebSockets, all
  of which Squeeze needs and would otherwise have to write and maintain.
- **Decided by:** the author, on the assistant's recommendation.
- **Considered:** a minimal internal messenger on plain WebSockets (full control, no dependency; rejected for
  the features above).
- **To verify:** the three features were stated from memory, and attaching Socket.IO to Slidev's dev server
  has not been tried. Both are checked by a spike before the transport design is fixed.

## 2026-12-18 — Squeeze sits beside Slidev's sync, not inside it

- **Now:** Squeeze runs its own server; Slidev's shared state is not used for anything the audience can
  affect.
- **Why:** read in Slidev's source (v53.5.1): its sync exists only in the dev server (a built deck falls back
  to `BroadcastChannel`, same browser only); it shares whole pieces of state, last write wins, while a vote is
  a command to validate and aggregate; and the state endpoint shows no access check, the presenter/viewer
  distinction being a client-side tag. The last point was read, not tested.
- **Decided by:** the author, in session.

## 2026-12-18 — The audience page is a route of the deck, and authority lives in the server

- **Now:** the audience joins through a QR code and opens a dedicated route of the same Slidev application.
  What it shows for each slide is written by the author in that slide. The server decides roles; the presenter
  authenticates with a secret generated at startup (set through the environment for a published server).
- **Why:** the author wants what Mentimeter does: the audience's view is custom per slide (an image shown on
  the slide is also on the phones, zoomable), so it must be authored with the slide. The author's condition:
  an attendee must not gain control by changing the URL.
- **Decided by:** the author, in session.
- **Considered:** a separate lightweight application fed with declared content only (lighter on the phone,
  but limited to predefined content types). A password chosen by the author for the presenter (same locally
  and online, but weak or committed passwords are a risk).
- **Known consequences, still to design:** on the local network a phone can reach Slidev's dev server and its
  unprotected state endpoint; a built site ships every slide, so quiz answers must be kept out of the bundle.

## 2026-12-18 — The entry page proposes nickname and e-mail by default

- **Now:** on joining, the audience is offered a form with nickname and e-mail, and a "continue anonymously"
  action that assigns a generated name (`<animal> <adjective>`). A token stored in the browser identifies the
  participant: one vote per device, surviving reloads. The form can be turned off per deck.
- **Why:** the author wants to convert part of an audience into contacts, at least for a mailing list.
- **Decided by:** the author, against the assistant's recommendation.
- **Considered:** immediate anonymous entry, with the e-mail asked later by an interaction the presenter
  launches ("want the slides?"). The assistant argued it loses fewer participants before the first vote and
  converts better; the author preferred visibility at the entrance.
- **Constraint that stays:** the e-mail is personal data. Consent to a mailing list is a separate, unticked
  choice and never a condition for taking part.

## 2026-12-18 — Two ways to run, one codebase

- **Now:** the server runs inside Slidev's dev server for a session on the local network, and the same server
  can be built and published online as an application of its own.
- **Decided by:** the author: "if the local network holds, great; if I want it online, I build it and publish
  it".

## 2026-12-18 — Stack and structure

- **Now:** a pnpm monorepo with three packages (the Slidev addon, the server, the shared contracts); storage
  behind a replaceable interface, with files in the deck's folder as the default; UnoCSS and CSS variables for
  styling; no chart library for simple shapes.
- **Why:** the three packages keep the client/server boundary explicit and let the server be published
  without the addon's code. File storage survives a restart with nothing to configure; a database store can
  be added for the published server. UnoCSS ships with Slidev, and CSS variables let components inherit the
  deck's theme.
- **Decided by:** the author, on the assistant's recommendations.
- **Considered:** a single package; storage in memory only (a crash during the talk loses votes and
  addresses) or a database from the start (a dependency for someone who only wants to try it); Bootstrap, as
  in the old prototype (a second style system inside Slidev); ECharts for the charts, proposed by the author
  and dropped after discussion: it draws on a canvas with its own theme and does not read CSS variables, it is
  large for a phone (not measured), and the word cloud needs a separate extension.

## 2026-12-18 — First milestone and scope

- **Now:** the first milestone is one multiple-choice poll working end to end on the local network: addon,
  embedded server, QR code, entry page, live results, protected presenter role. The long-term scope is every
  interaction that Mentimeter and similar tools offer, each as its own atomic task.
- **Why:** one real interaction crossing every layer is what fixes the common contract the others build on.
- **Decided by:** the author.
- **Considered:** foundations without any interaction (the contract would be designed without a real case);
  poll plus reactions (a better test of the contract, a longer milestone).

## 2026-12-18 — Working agreements

- **Now:** commits are autonomous at the end of each verified unit of work; pushing is on request; the author
  does not review diffs. The repository has a new history and replaces `Byloth/squeeze` on GitHub, whose
  earlier content is overwritten.
- **Decided by:** the author.
- **Considered:** keeping the old code on an archive branch; the author chose a clean history.
