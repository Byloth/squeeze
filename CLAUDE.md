# CLAUDE.md

Guidance for anyone, human or not, working in this repository. Keep it to what is durable; progress lives in
`TODOs/`.

## Project overview

Squeeze turns a [Slidev](https://sli.dev) deck into an interactive presentation: the author drops ready-made
components into the slides (polls, reactions, word clouds, questions from the audience, and the other
interactions known from tools like Mentimeter), the audience joins from their phones through a QR code, and
the results appear live on the slides. It is for people who already write their decks in Slidev.
See [docs/vision.md](docs/vision.md).

### Status

Kickoff, design phase. No code exists. The design documents are written one at a time, each through its own
rounds of questions with the author:

| Document | State |
|----------|-------|
| [docs/vision.md](docs/vision.md) | written |
| [docs/design/architecture.md](docs/design/architecture.md) | draft v0.1, waiting for the author's review |
| `docs/design/transport-and-security.md` | not started |
| `docs/design/interactions.md` | not started |
| `docs/design/audience.md` | not started |
| `docs/design/storage.md` | not started |

`TODOs/` is written in one pass once the design documents are agreed; from then on this section shrinks to
the milestone in progress and `TODOs/README.md` holds the state of the repository.

## How we work (read this first)

This project follows the *project method*: design documents in `docs/`, the roadmap in `TODOs/`, the journal
of decisions in `NOTES/`.

### 1. Raise your hand

**The most important rule.** If at any moment what has been built or decided no longer holds, stop and say so,
with the reasons (and measurements, when the point is performance), and propose the change. A change done well
is always preferred to something forced in to get it done.

Nothing is set in stone: every decision, including those marked `[Decided]`, can be reopened at any time.
Reopen it explicitly and on its own, never silently inside another plan.

### 2. Discuss before writing

A new document, a design choice, a change to a documented rule: talk first, write after agreement. A question
is a question: asked why something is so, explain and change nothing. Agreeing on a point while planning
settles the plan; it is not an order to start building. Before building, present the plan and wait for a yes.

The author does not review diffs in this project: once a text is agreed in conversation it is written and
committed. The discussion is the review, so nothing that was not discussed is marked `[Decided]`.

### 3. The ideal first, in small slices

Propose the best solution with its trade-offs, not the cheapest step from the current state; the author decides
how much to take on. Build it in slices that can be reviewed line by line, one thing at a time.

There are no deadlines and no users to protect: "faster" is never an argument, and backward compatibility is
not a constraint.

### 4. Design documents first

Every non-trivial subsystem starts from a design document in `docs/design/`, written through rounds of
questions with the author. Statements carry `[Decided]`, `[Proposal]` or `[Open]`, and decisions a stable
identifier. A task that needs a design decision stops until the decision is in its document. When the code
departs from a document, the document is updated in the same change.

### 5. Documents describe the present; the journal keeps the past

- `TODOs/` and `docs/` always state the current truth, as if it had always been so. No "previously", no "now
  instead". A session starting cold reads `CLAUDE.md` and `TODOs/README.md` and is never misled.
- Every decision taken or changed gets an entry appended to the file of the same name in `NOTES/`: what it
  was, what it is, why, who decided, what it replaces. Entries are never edited.
- `NOTES/` is not read at the start of a session. It is read when someone asks why, and **before reopening or
  reversing a decision**. If no reason is recorded, say so; do not invent one.
- A change is complete only when every document that refers to it has been updated.
- Something to do later is written down when it comes up: a numbered task in its area file, or a line in
  `TODOs/99-deferred.md`.
- Before a session ends: checkboxes, the state in `TODOs/README.md`, and the entries in `NOTES/` are up to
  date. The next session knows only what was written.

### 6. The roadmap is a living plan

Task numbers are stable, the plan is not: later tasks may be reordered, merged, split or dropped for a stated
reason. Build fully what a later task depends on; elsewhere define the contract and leave the implementation
until something needs it. Work goes one milestone at a time.

Each interaction type (poll, reactions, word cloud, …) is its own task, built atomically.

### 7. One place for each fact

Link instead of repeating. A convention applies everywhere or nowhere. What is replaced is removed, code and
text alike, in the same change. A rule that must hold in future sessions is written here or in a document,
not left in a conversation.

### 8. Commits

- Commits are **autonomous**: one at the end of each verified unit of work, without asking.
- `TODOs/`, `NOTES/` and `docs/` are versioned with the code.
- Messages are in English, `type: Sentence describing the change.` (`feat`, `fix`, `docs`, `chore`,
  `refactor`, `test`), ending with the co-author trailer of the assistant that wrote the change.
- Pushing is done only when the author asks for it.
- A change that touches only documents does not need the checks run before it.

### 9. Languages

Code, documents and commit messages are in English, written to be read by an agent as much as by a person.
The conversation with the author is in Italian.

## Architecture

In brief; the detail is in [docs/design/architecture.md](docs/design/architecture.md).

- A **Slidev addon** provides the components used in the slides, the audience page (a route of the same
  Slidev application) and the presenter's controls.
- A **server**, built on Socket.IO, owns every piece of shared truth: who the presenter is, which slide is
  current, the state of each interaction, the answers. It runs inside Slidev's dev server for a local
  session, or on its own when the deck is built and published.
- A **contracts** package holds the types both sides share.

Authority lives in the server, never in a URL: an attendee cannot gain control of the presentation by
changing the address.

## Where things live

- `TODOs/README.md`: the index of the roadmap and the state of the repository. Start here (once it exists;
  until then, the Status section above).
- `TODOs/NN-area.md`: the tasks of one area.
- `NOTES/NN-area.md`: the journal of that area's decisions. `NOTES/00-project.md` holds those that cut across
  areas, starting with the decisions taken at kickoff.
- `docs/vision.md`, `docs/design/`: what and why.
- `packages/`: the source, one directory per package (see the architecture document).

## Commands

None yet. The build, run and check commands are recorded here when the tooling task sets them up.

## Conventions

- Formatting follows `.editorconfig`: four spaces, LF, UTF-8.
- TypeScript everywhere, Vue 3 single-file components for the interface.
- Styling uses UnoCSS, which Slidev already ships, and CSS variables, so components inherit the deck's theme.
- No chart library for simple shapes (bars, scales, rankings): they are Vue components animated with CSS. A
  specialised library is brought in only for an interaction whose layout is genuinely hard, and is chosen in
  that interaction's task.
- Linting and test conventions are recorded here when the tooling task sets them up.
