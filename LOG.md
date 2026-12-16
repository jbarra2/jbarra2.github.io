# Build Log

A running record of what I asked the chat AI for and what changed.

**Chat AI used:** Claude

---

## 1. Page structure

**Asked:**

> I need a single-page portfolio for a class assignment. It needs a short
> "about me" section and five cards, one per course artifact. Each card needs a
> title, a link, and a short reflection. What's the simplest HTML structure that
> makes the cards easy for me to edit later?

> Should I use a framework, or plain HTML/CSS/JS?

**What came back / what changed:**

- Claude suggested plain HTML, CSS, and JS since the site is static and small.
  No build step means GitHub Pages can serve it directly.
- Created `index.html` with a header, an about section, and five `<article>`
  cards that share one structure.
- Each card has a `data-status` attribute (`done` or `placeholder`) so I can
  style finished and unfinished cards differently without changing the markup.
- Added an HTML comment above the cards explaining how to edit one.
- Name and bio are marked `TODO` / "Your Name" until I fill in real text.

## 2. Dark theme

**Asked:**

> Can you style this as a minimal dark page? Keep it readable, and make the
> finished card look different from the placeholder cards so I can tell them
> apart at a glance.

> The page is short. Do I still need the About and Artifacts links in the
> header, or can I drop the header entirely?

**What came back / what changed:**

- Added `css/styles.css`: dark background, light text, one warm accent color
  for links, and a two-column card grid on wider screens.
- The Artifact 1 card spans the full width and has a slightly warmer border.
  Placeholder cards use muted text.
- Removed the header. About and Artifacts were only in-page jumps, and the
  whole page fits in a short scroll.

## 3. Card text

**Asked:**

> Draft the Artifact 1 card: a one-line description, a link, and a short
> reflection on how building the page went.

> Cards 2 through 5 need my own ideas, but I want to brainstorm first. Give me lists and
> I'll keep the ones I like.

> Replace the session-board idea. One card should be Focusqueue: tasks with a
> title, description, due date, and difficulty, plus an optional group. I want
> a view for one group and a view for every task. Easiest tasks with the
> closest due dates come first.

> Another card should be a resale inventory app. My example is a fragrance
> spreadsheet with brand, model, size, buy price, market price, and sale
> price, but the app should work for any product.

> The last card is a home for project ideas. You save an idea, a chat helps
> you turn it into a plan, and it stays until you have time to build it. Theme
> it as a rocket: the idea starts as the base, the plan adds parts, and
> starting the real project is the launch.

> Build sheet needs two modes. One is for before and during the build: parts,
> cost, and install order. The other is for after the build is done, a page
> that shows the finished car, the mods, and the stats.

> Reorder the placeholder cards. Focusqueue is Artifact 2, Stack is Artifact
> 3, and Build sheet is Artifact 5. Leave Resale inventory as Artifact 4.

**What came back / what changed:**

- Filled the Artifact 1 card and pointed it at `https://jbarra2.github.io`.
- Left cards 2 through 5 as placeholders, with these ideas:
  - Artifact 2, Focusqueue: a task queue with optional groups.
  - Artifact 3, Stack: project ideas assembled like a rocket, then launched
    when it is time to build.
  - Artifact 4, Resale inventory: buy, market, and sale prices for any
    product.
  - Artifact 5, Build sheet: a planning mode while the car is being built,
    and a showcase of the finished car, its mods, and its stats.
- Reflections on cards 2 through 5 still say "Not started yet."

## 4. Artifact 2 card

**Asked:**

> Let's fill in the card for focusqueue in our portfolio site

> (answering which layout to use) Only Artifact 1 full width.

**What came back / what changed:**

- Marked the Artifact 2 card done. The idea text is replaced by a short summary of
  the finished app, and the reflection says how the build went and what I learned.
- The link points to the repository on GitHub, `https://github.com/jbarra2/focusqueue`.
  There is no live site on purpose: the app only listens on `127.0.0.1`, so it runs
  on one computer.
- On wide screens every done card spanned both columns, which would have put
  Artifact 2 on its own row. The full-width rule now names `#artifact-1`, so the
  grid stays one wide card, then two rows of two. A done card still gets the warm
  border and full-color text.
- Cards 3 through 5 are unchanged.

## 5. Rename Artifact 3

**Asked:**

> What are some other good names to replace "Stack" for my third artifact? I
> want to keep the same idea but brainstorm a different name

> Launchpad or liftoff?

> Let's change the name to Launchpad please

**What came back / what changed:**

- Claude pointed out that "Stack" also clashes with the card stack in the
  Focusqueue card, then suggested names grouped by theme.
- Claude recommended Launchpad over Liftoff. The card describes a place where
  ideas are assembled and then launched, and a launchpad is that place.
  Liftoff only names the last step.
- Renamed the Artifact 3 card title from Stack to Launchpad. The summary,
  link, and reflection are unchanged, and the card is still a placeholder.

## 6. Artifact 3 card

**Asked:**

Fill in the Launchpad card from what its repository says, now that the project is
done. Along the way, I asked for card links that are easier to tap on a phone, and
for the links and reflections of cards in the same row to line up.

**What came back / what changed:**

- Marked the Artifact 3 card done, with a summary of the finished app, a link to
  its repository on GitHub, and a reflection on how the build went. There is no
  live site yet: the app runs on one computer until it is hosted.
- Two independent reviews checked the card against Launchpad's own docs, and the
  claims that went too far were corrected.
- Every card link now has a 44-pixel tap area on a phone, without changing how the
  cards look.
- On wide screens, the two cards in a row share their rows (CSS subgrid), so the
  links and reflections line up. Phones and older browsers keep the old layout.

## 7. Artifact 4 card

**Asked:**

Replace the Resale inventory idea with TeachBack, a two-week team project, and fill
in its card now that the first week is done.

**What came back / what changed:**

- Artifact 4 is now TeachBack, with a summary of the app my team is building, a
  link to its repository on GitHub, and a reflection on the first week. The Resale
  inventory idea is dropped.
- The card is marked in progress, in its label and with a new `in-progress`
  status, because the project continues next week. It uses full-color text like a
  done card, without the done card's warm border.
- The editing note above the cards now explains the in-progress status.

## 8. Artifact 4 card, finished

**Asked:**

Fill in the TeachBack card now that the project is complete.

**What came back / what changed:**

- Marked the Artifact 4 card done, so it drops "In progress" from its label and
  gets the done card's warm border.
- The summary now describes the finished app, including how each quote in the
  feedback is checked against the notes, and how a grade it can't back leaves
  progress alone. The claims were checked against TeachBack's docs and my
  journal.
- The reflection now covers both weeks: the groundwork in the first, and in the
  second the backend tasks I picked up, cutting deployment, and the bug bash. It
  ends on leading the team, the part of this project the other artifacts didn't
  have: keeping people moving, and listening to them.

## 9. Artifact 5 card

**Asked:**

Replace the Build sheet idea with Nightshift, my last and biggest project, and
fill in its card from what its repository says, now that the plan and the
scaffold are done.

**What came back / what changed:**

- Artifact 5 is now Nightshift, with a summary of the home lab and AI on-call
  engineer it will become, and a link to its repository on GitHub. The Build
  sheet idea is dropped.
- The card is marked in progress, because the project runs to the end of the
  quarter.
- The reflection covers the first week: a plan written as a priority order,
  three rounds of review before anything was built, and a repository whose git
  hooks were tested by breaking each protection on purpose. It ends on what
  shaped the design most: the server has to come back on its own.
- The claims were checked against Nightshift's docs.

## 10. Artifact 5 card, second week

**Asked:**

Update the Nightshift card for the project's second week, from what its
repository says.

**What came back / what changed:**

- The reflection now covers the second week: the server work slipped a week,
  and the runbook for a stolen laptop is ready before any token goes on the
  server. It ties that runbook to the earlier choice to drop full-disk
  encryption.
- The sentence on the git hooks was cut to keep the reflection short. The
  summary is unchanged, since the server work is still ahead.
- The claims were checked against Nightshift's docs.

## 11. Artifact 5 card, third week

**Asked:**

Update the Nightshift card for the project's third week, and say on it which
items in the plan's priority order are running on the ThinkPad.

**What came back / what changed:**

- The reflection now says that nothing in the priority order runs on the
  ThinkPad yet: the week went to hardening Nightshift's git hooks, and the
  server's setup scripts and its reinstall come next.
- That sentence replaces the one on the stolen-laptop runbook, to keep the
  reflection at four sentences. The summary is unchanged.
- The claims were checked against Nightshift's docs.

## 12. Artifact 5 card, fourth week

**Asked:**

Update the Nightshift card for the project's fourth week. No Nightshift work
happened that week, so the card says so and gives the plan for the last week.

**What came back / what changed:**

- The reflection still says nothing in the priority order runs on the ThinkPad
  yet. It now says the week was lost to things outside the course, and that
  the server's reinstall and its setup scripts move to the start of the final
  week.
- The other three sentences and the summary are unchanged, so the reflection
  stays at four sentences.
- The claims were checked against Nightshift's log and plan.

## 13. Artifact 5 card, finished

**Asked:**

Finish the Nightshift card for the final submission, from Nightshift's README,
log and plan. It should say what is built, claim nothing runs that doesn't,
point to the services coming next for the demo video, and leave the video link
for later.

**What came back / what changed:**

- Marked the Artifact 5 card done, so it drops "In progress" from its label and
  gets the done card's warm border. The course part is finished, and the
  project continues.
- The title stays "Nightshift", like the other cards. The summary now opens "A
  self-hosted home lab", and says what the laptop will do once it is built.
- The reflection is rewritten for the whole project: what I built (the plan and
  design docs, the decision records, the runbooks, the tested git hooks and the
  reinstalled server), the services coming next, with the first of them ready
  for the demo video, and what I learned.
- The claims were checked against Nightshift's README, log and plan.

## 14. Extra artifact cards

**Asked:**

Add cards for my two extra artifacts, datestamp and pretrip, from what their
repositories say, in a section of their own below the five.

**What came back / what changed:**

- A new "Extra artifacts" section below the five, with the same card layout.
  Extra Artifact 1 is Datestamp and Extra Artifact 2 is Pretrip. Both are
  marked done, and each links to its repository on GitHub.
- Each reflection leads with what I did first, and ends on what I learned.
- The About text now mentions the two extras, and the editing note above the
  cards says where extra cards go.
- The claims were checked against each project's README and log.

## 15. Nightshift demo video

**Asked:**

Add the Nightshift demo video to the Artifact 5 card, and bring the reflection
up to date with what runs now. I read the new text before the page changed.

**What came back / what changed:**

- The card now has two links, the 98-second demo and the source on GitHub. The
  demo link plays the video in the browser.
- The reflection now says that the first services run on the server, that a
  real alert reached Discord, and that the AI on-call agent still runs on my
  PC, on made-up alerts. It no longer says the services come next.
- A small wrapper holds the two links, so the cards in a row stay lined up and
  each link stays easy to tap on a phone. The editing note above the cards
  says how to use it.
- The claims were checked against Nightshift's log.
