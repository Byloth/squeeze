# Vision

## What Squeeze is

Squeeze makes a [Slidev](https://sli.dev) deck interactive. The name says the aim: to squeeze the best out of
an audience, by letting it answer, react and ask instead of only watching.

An author who already writes decks in Markdown and Vue adds Squeeze as a Slidev addon and uses its components
in the slides. During the talk:

- the **audience** scans a QR code and lands on a page made for a phone. It follows the presenter: for each
  slide it shows what the author chose to show there, which may be an interaction (a poll to vote in), or
  content of the slide itself (an image that can be zoomed, a text);
- the **slides** show the results live, as they come in;
- the **presenter** drives everything: which slide is current, when an interaction opens and closes, which
  questions from the audience are shown.

## Who it is for

People who present with Slidev and want what tools like Mentimeter offer without leaving their deck, their
theme and their repository, and without handing the session to a hosted service.

## What it offers

- A **collection of interactions**, each a ready-made component: multiple-choice polls, reactions and emoji,
  word clouds, questions from the audience, and over time the other formats such tools are known for (open
  answers, scales, rankings, quizzes with a leaderboard). Each is added on its own, on top of one common
  contract.
- An **audience page** that is part of the deck: what the audience sees for a slide is written by the author
  in that slide.
- **Participation without an account.** The entry page proposes a nickname and an e-mail address, with a way
  to continue anonymously under a generated name. Subscribing to a mailing list is always a separate, explicit
  consent: an author may want to turn an audience into contacts, never by making it the price of taking part.
- **Two ways to run it**, with the same code: inside Slidev's dev server on the local network, with nothing
  to set up; or built and published online as an application of its own, for a larger or remote audience.
- **Results that outlive the session**: answers, questions and collected addresses are stored and can be
  exported.

## What it will not be

- **Not a general-purpose realtime library.** Squeeze uses Socket.IO for transport. The earlier `crowley` and
  `aziraphale` libraries, from which the project started, are not continued.
- **Not a hosted service.** There are no accounts, no dashboard, no billing. An author runs their own
  instance.
- **Not a presentation tool.** Slides, themes, navigation, export and presenter mode stay Slidev's. Squeeze
  does not work outside Slidev.
- **Not a replacement for Slidev's own sync.** Slidev keeps synchronising its own state its own way; Squeeze
  neither extends nor depends on that mechanism for anything the audience can affect.

## Principles

- **The developer experience comes first.** Adding an interaction to a slide is one component and a few
  props. Whatever can have a sensible default has one.
- **The server is the only authority.** Roles, the current slide and every result are decided there. Nothing
  an attendee can do in the browser gives control of the presentation or a second vote.
- **The room's network is hostile.** Conference Wi-Fi drops and phones go to sleep: reconnecting must bring an
  attendee back to the current state without losing or duplicating an answer.
- **The deck's look wins.** Components inherit the theme of the deck and can be restyled by the author.
