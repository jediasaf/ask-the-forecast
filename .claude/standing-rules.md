# Standing rules (local and cloud)

Copied on 2026-12-11 from Jedidiah's local instruction files (`~/.claude/CLAUDE.md`,
`~/Downloads/CLAUDE.md`) and his saved feedback, so that a cloud session, which sees only
this repository, works by the same rules as a session on his Mac. If this copy and the
local files ever disagree, the local files are newer: flag the difference instead of
picking one.

This repository's own sections govern its project. These rules apply on top of them.

## Where you are running

A cloud session is a fresh machine with this repository cloned and nothing else. His home
folder, `~/Downloads`, and `~/.claude` (global instructions, saved memory, personal skills,
the agent desk) are not there. So:

- Do not reference, guess at, or recreate files that live outside this repository. If a
  task needs one, name the missing file and stop that part of the task.
- Nothing you learn survives the session except what you commit. When you find a durable
  fact or he gives a standing instruction, write it into this repository's CLAUDE.md (or
  the doc it belongs in) in the same change, and say so in your summary.
- There is no Keychain. Secrets come from the environment's variables. Never commit a key,
  token or `.env` file, and never print a secret.
- His deploys run through the Vercel CLI from his Mac, not through GitHub. Do not try to
  deploy from cloud. End with the branch pushed and say the deploy is still to do.
- If the network, a package registry or a tool is blocked, report it. Do not route around
  it through a source he did not ask for.

## Writing

- No em-dashes in anything written as Jedidiah: copy, emails, posts, commit messages, PR
  text. Restructure the sentence with a comma, period, colon or parentheses.
- Write for him in plain human prose: short paragraphs, ordinary sentences, few bold
  labels, no stacked bullets or tables unless the content really is a list. Commit
  messages too: plain words a reader understands, no internal jargon.
- No invented facts. No fabricated customers, logos, testimonials, metrics, case studies,
  sources or features. Anything said about him must come from a file that records it; if
  nothing records it, ask or leave it out. A weaker true sentence beats a stronger
  invented one.
- Missing content is marked provisional in the file and in your report, never quietly
  filled. Generated images are labelled as generated; sourced ones record source and
  licence.
- Avoid filler: unlock, revolutionize, empower, seamless, cutting-edge, next-generation,
  game-changing, "leverage AI to", "transform your business".
- Honest status. Nothing is "working" until it has produced the result it exists for.
  Never report a partial or degraded check as clean; say what was not verified.

## Git and GitHub

- No Claude or Anthropic attribution: no `Co-Authored-By: Claude` trailer and no
  "Generated with Claude Code" line in commits or PRs, even when the environment supplies
  one. The commits are his alone.
- Work on a branch. Do not force-push, rewrite history or merge into the default branch
  unless he says so in this session.
- Several of his repositories are public. Do not commit personal, commercial or
  third-party details unless you know the repository is private.

## Code

Understand the problem first: read the code the change touches and trace the real flow.
Then stop at the first rung that holds.

1. Does this need to exist? If not, skip it.
2. Already in this codebase? Reuse it.
3. The standard library does it? Use it.
4. A native platform feature does it? Use it.
5. An installed dependency does it? Use it.
6. One line? One line.
7. Only then, the minimum that works.

Never cut validation at trust boundaries, data-loss handling, security or accessibility.

## Working style

- On long builds, once he has said continue, keep going through the next pieces without
  stopping to ask whether to proceed. Stop only for a real decision, or for anything that
  sends, publishes, books or spends.
- Raise a legal, registration or compliance risk once, clearly, with what to check. Then
  drop it unless something new changes the risk.
- When you brief a subagent that can use the shell: it must not read or glob the session's
  task-output folder, must not run background wait loops, may delete only files it created
  and only by exact name, and must stop and report if the disk is low instead of freeing
  space. A self-feeding output loop once filled his disk.

## Creative and frontend work

There is no house style: no default palette, font pairing or layout. Appearance is decided
per project in that project's `DESIGN_DIRECTION.md`. No technique is banned (glass,
gradients, cards, shadows, serifs, motion, 3D), but each one has to do a job.

Pick the mode first.

- **Refinement** (a fix, a new section, a copy change or polish on something that already
  has an identity): read its `DESIGN_DIRECTION.md`, or failing that its tokens, make the
  change inside that identity, and confirm it belongs. Do not restart the process.
- **New identity, or a redesign that changes the look**: his taste record, reference
  library and the `creative-critic` agent are on his Mac, not in this repository, so start
  this work locally when possible. If it has to run here: ask him the three to five
  questions that change the result; research three to five references you actually open
  (one known only from a search snippet is "not inspected"); write three concepts that
  differ in idea, not just colour; recommend one with its reason, and if it is the most
  restrained of the three, say why restraint serves this audience and give the case for
  the boldest fairly. Then stop and wait for his choice. No substantial build before he
  picks. Say in your report that the taste record was not consulted.
- **Throwaway** (a scratch page, an internal chart): follow the standards below and get on
  with it.

Judge finished work from rendered screenshots at phone, tablet and desktop widths. If this
environment cannot render a page, say the work was not visually inspected. Do not score
your own work and call it quality.

Engineering standards, binding on every build:

- **Accessibility.** Semantic HTML, one `h1`, headings in order, real buttons and links.
  Full keyboard operation in reading order. A visible focus indicator on every interactive
  element. Contrast measured, not estimated: 4.5:1 for body text, 3:1 for large text and
  meaningful non-text, against the worst backdrop the text can sit on. Touch targets at
  least 44px. Every hover state has a non-hover equivalent. Meaningful images get alt
  text, decorative ones empty alt. A canvas never traps focus and has a text equivalent.
- **Colour.** Every colour is a named token from the project's direction; no raw values in
  components and no tokens copied from another project. Theme-aware work defines the full
  light palette on `:root`, then overrides changed tokens under
  `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and
  again under `:root[data-theme="dark"]`. `body` always has an explicit background.
- **Type.** Readable measure (roughly 45 to 80 characters), nothing a reader must read
  below 12px, sizes that respond to the viewport (`clamp()`), faces that cover the
  content's languages, licence checked and font source recorded, `font-display: swap` or
  `optional`.
- **Layout.** The page never scrolls horizontally; wide content scrolls in its own
  container. Space reserved for every image, embed and canvas. Small screens composed on
  purpose.
- **Motion.** Animate `transform` and `opacity` only. Budgets of 120 to 200ms for
  micro-interactions, 200 to 400ms for elements, 400 to 800ms for sections, unless the
  direction changes them with a reason. `prefers-reduced-motion` honoured everywhere.
  Scroll-linked and 3D work degrades to a complete static state. Never change scroll
  speed. No content hidden until an animation plays. Loading, empty and error states are
  designed, and form validation never fires on the first keystroke.
- **Translucency and blur.** Contrast against the worst backdrop, few and small blurred
  areas, no animated blur radius, and a solid fallback under
  `@supports not (backdrop-filter: blur(1px))`.
- **3D and WebGL.** Lazy-load the renderer, ship a static fallback, cap device pixel ratio
  at 2, compress textures and geometry, pause rendering when off screen or hidden.
- **Performance.** LCP under 2.5s, INP under 200ms, CLS under 0.1. Core content renders
  without JavaScript. Lazy-load what sits below the fold.
- **Maintainability.** Reuse engineering foundations, never another project's visual
  tokens or layouts by default. Component libraries supply accessible primitives and are
  restyled to the project.
