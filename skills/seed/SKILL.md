---
name: seed
description: Turn a codebase into a "seed" — a shareable folder that carries a project's idea, context, commitments, examples and checks, so another person's coding agent can grow their own version without ever seeing the code. Use when the user wants to share what they built without open-sourcing it, says "make a seed", "/seed", "spec this so someone else can build it", or wants a stack-agnostic handover of a project.
---

# Seed

A **seed** is what you share instead of code. It carries everything another builder needs
to grow their own version — the idea, the context, what it must and must never do, concrete
examples, and a way to check the result — and nothing that ties them to your implementation.

> Same seed, different soil, different plant — but you can check it's the right species.

Keep the metaphor in mind; it settles most judgment calls:

- **An idea is a description of the plant.** It's easy to admire and grows into anything.
- **Code is a cutting.** It's an exact clone that only thrives in the parent's soil, and it
  gives everything away.
- **A seed carries the genetics.** It carries what makes it *this* plant (the commitments)
  and leaves out how the parent happened to grow.
- **The receiver's stack is the soil.** Ask about it (profile questions); don't prescribe it.
- **The checks are the species test.** However it grew, is it the right species?

When unsure whether something belongs in the seed, ask: *is this genetics, or is it how my
plant happened to grow?*

You are running on the **author's** machine, reading their code. The code never leaves; only
`seed/publish/` does — as its own small repo, once the author is satisfied with what it
reveals. Your job is to extract what matters and leave behind what doesn't.

## Principles

- **Describe what, not how.** No copied code, no verbatim prompts, no file-by-file tour. The
  receiver should be free to use any stack. Interface shapes may be written in neutral
  notation (JSON-ish, tables), never as source. That freedom covers the inside. What the
  project produces for other systems is part of what it is, vendor names included: files in
  a set format, calls to a named service, resources for a named platform. Keep those exactly.
- **Idea and context first.** Most of the value is *why*: the problem, the principles, the
  non-goals, the decisions that were made the hard way. Prose carries this well.
- **Pin what prose can't.** Interfaces, data shapes, invariants and must-nevers go in as
  exact commitments. This is where rebuilds silently diverge.
- **Show, don't only tell.** Concrete examples (input → expected behaviour) carry things a
  spec misses. Derive them from the real code and tests, not from imagination.
- **"Good" is not "correct".** Where quality is a judgment (tone, ranking, difficulty,
  UX feel), give labelled good/bad examples and a rubric, not rules.
- **The author controls disclosure.** Nothing is final until they have reviewed what the
  seed reveals.

## Step 1 — Read the project

Gather everything you can before asking anything. The project already holds most of the
idea, context and history; the author should only be asked what it genuinely can't tell you.

Build understanding from, in rough order of value:

- README, docs, design notes, AGENTS/CLAUDE files — stated intent and principles.
- **Tests** — the author's own statement of what must hold. Mine them hard.
- The core modules — entry points, data model, state transitions, external boundaries
  (APIs, storage, LLM calls, filesystem, network).
- **The why, where it's actually written down.** Dead ends, reversals and "never do X" fixes
  are the most valuable context and never appear in code. Look in this order:
  1. PR descriptions (`gh pr list --state all` and `gh pr view`) and issues.
  2. Design, review and post-mortem docs; TODOs and changelogs.
  3. Commit messages with bodies, and large or reverting commits (`git log --stat`).
  Terse commits ("Update", "fix") carry almost nothing; don't spend effort on them beyond
  the timeline.
- Config and constants — thresholds and defaults often encode hard-won decisions.
- Build and deploy config — reveals the shell around the core (mobile wrapper, server,
  CLI) and what's incidental.

Read the project yourself unless it is too large to read in one pass. Subagents multiply the
cost: each re-reads what it needs, and you then have to check its report against the source.
In one trial, five readers and three writers on a service of about 6,000 lines used well
over a million tokens. For a project that does need them, tell the author first how many
you plan to start and roughly what that costs, and get a yes. Then fan out read-only ones by
area and have them report conclusions with `file:line` evidence, not file dumps. The same
areas work as a reading order when you go through the project alone:

- **Core rules** — the runtime behaviour, state model, invariants, and examples from tests.
- **Data and quality** — the content or data model, pipelines, and what makes output good
  or bad, with labelled real examples.
- **History and decisions** — timeline, key decisions with reasons, open problems, and
  decisions whose reason isn't recorded anywhere.
- **Shell, meta and privacy** — features around the core (core / optional stage / shell),
  what could reasonably differ (profile questions), and sensitive material by location.

### Record where docs and code disagree

Keep an explicit list of every place the docs, tests, code and history disagree (a
threshold, a level number, a rule the docs state but the code doesn't enforce). Each one
decides what the seed says. For each, note what each source says. Default to
the **code** as the truth of current behaviour, unless the project says otherwise, and
carry the rest into Step 2 or the review.

### Look for sensitive material across the whole repo

Not just what might end up in the seed: committed `.env` files, admin endpoints, store and
team identifiers, deployment URLs, and **personal data committed in docs** (user reports,
support exports, logs with real comments or emails). Record locations only; never copy the
values. Anything found here is withheld from the seed and listed in the review.

From this, draft your own answers to the scoping questions:

- **What is the product?** One sentence.
- **What is the core?** Which parts the seed should regrow; which are shell or incidental
  (wrappers, admin tooling, i18n, deployment). Signals: where the tests concentrate, where
  history is densest, what the README leads with.
- **What looks private?** Prompts, model/tuning parameters, datasets, credentials,
  client or internal-system names, anything commercially distinctive.
- **Who is it for?** Default to a capable peer outside the author's team.

Record each answer with its evidence and a confidence level.

## Step 2 — Ask only about the gaps

Show the author a short summary of what you found (product, core vs. shell, proposed
private list) so they can correct it at a glance. Then ask what the project couldn't answer.

**Settle what "the same" means first.** Everything else in the seed hangs on it, and if you
don't ask, whatever compares a rebuild with the original later decides it silently. Draft the
answer from what you read and have the author confirm it:

- **What is fixed**, because something outside the project depends on it: the inputs it
  accepts, what it produces for other systems, stored data, names other systems read.
- **What is free**: normally everything inside.
- **Which differences don't count**: wording, generated ids, timestamps, timing, logs, how
  often and in what order it reads.
- **Which wins when the seed's prose and its checks disagree.** The default: the builder
  follows the check and records the disagreement in its gap log.

This becomes the first commitment in `COMMITMENTS.md`. The checks, and any comparison run
later, use the same rule.

**For the rest, there's no fixed number of questions; there's a bar.** Ask a question only if both hold:
the project can't answer it, and the answer changes what the seed says. Everything that
fails the bar becomes an `(inferred)` default in the review instead. Ask the questions
together in one batch, most consequential first, using a structured question tool if your
agent has one (split into several calls if the tool limits how many fit in one). Typical
candidates:

- Disagreements from Step 1 where the difference changes what the seed says. Skip ones where
  the code is clearly current, and unexplained reversals that don't affect the rebuild.
- Whether a borderline part is core or incidental, when the evidence is split.
- **Whether the rebuild will replace a running instance**: the author's own, or one the
  receiver inherits along with its data. If it will, settings names and stored data stop
  being incidental (see Step 3).
- **How much to disclose**, when the project has valuable data, prompts or tuning. Offer
  levels, e.g. principles only / principles + a small real sample, with tuning as ranges /
  the full dataset and exact values. Secrets and personal data are always withheld; don't
  ask about those.
- Intent that exists only in the author's head: what "good" feels like, what they'd change
  if rebuilding, what they'd never compromise on — only if the project is silent on it.

Offer your inferred answer as the first option for each, so confirming is one click. If
the project answered everything, skip the questions and say so. Keep a list of anything
still uncertain; it goes into the review in Step 6 rather than blocking the work.

## Step 3 — Sort every decision

For each meaningful decision you find, put it in exactly one pile:

| Pile | Meaning | Goes to |
|---|---|---|
| **Commitment** | Must hold in any faithful rebuild | `COMMITMENTS.md` |
| **Choice** | Reasonable builders could differ; depends on their setup | Profile question in `README.md` |
| **Incidental** | Framework, library, file layout, style | Dropped |
| **Private** | Author asked to withhold it | Dropped, but noted in the review |

The test for commitment: *if a rebuild got this wrong, would the author say "that's not my
thing"?* When the evidence is thin, make your best call, mark it `(inferred)`, and add it to
the review list — don't interrupt the author for each one. Over-committing anchors the
receiver to your stack; under-committing lets the rebuild drift.

Three places the piles blur in practice:

- **Constants.** A cap, timeout, window, weight or threshold is a commitment only when a
  test, doc or history records *why* it has that value (a safety property, a reversal). A
  constant with no recorded reason is a Choice: state it once, as the default to a profile
  question, and don't restate it as a must in `COMMITMENTS.md`. The review's list of
  "decisions with no recorded reason" and `COMMITMENTS.md` should not overlap.
- **Vendor names in vocabularies.** Enums, id prefixes and op names often embed the
  original's providers (`source: "gmail"`, `wa:` handles). Decide once: either generalise
  them everywhere — commitments, examples, vectors, adapter ops — or keep them everywhere
  and list them as disclosed in the review. Never say "rename to your own" in a commitment
  and then assert the literal in a vector. When the vendor-specific thing is the project's
  output (a manifest for a named platform, a secret in a named manager), there is nothing to
  generalise: keep it, list it as disclosed, and tell the author that the seed may be
  shareable only inside their team.
- **Settings names and stored data.** Usually incidental. When the rebuild will replace a
  running instance, they are what makes the swap possible: commit to the names and the
  data format, or say in the seed how existing configuration and data are carried over.

## Step 4 — Write the seed

Everything goes in one directory, `seed/` at the author's repo root (ask before touching an
existing one). It holds what the author needs — the review, the adapter, the sources map —
and, in `seed/publish/`, the seed itself. `seed/publish/` must be releasable whole: every
file in it is for the receiver, nothing in it needs stripping first, and it becomes the new
repo as-is. Anything for the author's eyes only lives one level up (see Step 5 and Step 6).
Don't `git init` inside `seed/publish/`: a nested repo becomes an embedded submodule the
moment the author commits `seed/`; publishing works from a copy instead.

```
seed/
  REVIEW.md        for the author — what the seed reveals, what to confirm, findings
  adapter/         wraps the author's code so checks/ can be re-run as the project changes
  sources.md       each example and vector → the original test it came from
  publish/         THE SEED — releasable whole; this is what becomes the new repo
    README.md      start here — idea, context, principles, profile questions, how to build
    COMMITMENTS.md interfaces, data shapes, invariants, must / must-never
    examples/      concrete behaviour, one file per area
    checks/        runnable or gradeable checks against any build
```

### Keep it smaller than the code

A seed larger than its source has stopped being the smaller thing to hand over. In one trial
a seed written with no size limit came out larger than the code and tests it described.
In the next, per-file word budgets cut the prose to about a third of that, for a slightly
larger codebase; the scenarios then made up most of the seed's size.

- Before writing, set a word budget for each prose file and a count for the scenarios, and
  hold to them.
- State each rule once. Prefer a table to a paragraph.
- Give a constant once, as a default, not in every sentence that uses it.
- Write scenarios for what the original's tests assert and for the behaviour most likely to
  be rebuilt wrong. One scenario per rule is enough; don't enumerate every input.

### `README.md`

- **Open with the framing**, one or two lines for the receiver: this is a seed, not a
  cutting. Grow your own version in your own soil. The commitments are the genetics to
  keep, and the checks confirm it's the right species.
- **What it is** — one paragraph a stranger understands.
- **The problem and who it's for.**
- **The core loop / how it works** — conceptually, as a user or system experiences it.
- **Principles** — what it optimises for, in priority order.
- **Non-goals and when not to build it.**
- **Decisions and why** — the non-obvious ones, especially from history ("we tried X,
  it failed because Y"). This section is the seed's biggest advantage over code.
- **Profile questions** — the Choices pile, phrased as questions the building agent must
  ask its user before building, each with the author's own answer as a stated default.
- **Build instructions for the receiving agent** — e.g.:
  *"Read this whole folder. Ask the profile questions. Build in the stages below, running
  `checks/` after each. Do not search for or copy any existing implementation."*
  Give 3–6 stages, core first, each ending with which checks should pass. Also tell the
  agent to keep a **gap log** while it builds: every place the seed was silent, ambiguous
  or contradicted itself, what it decided, and how confident it is. Ask for the log back.
- **How to check your build** — the receiver has never seen `checks/` before, so say how it
  works in a few lines: write the adapter described in `checks/ADAPTER.md` (glue around your
  own code, ~200 lines, implement ops as the stages that need them land); run
  `python3 checks/run.py --adapter "<your command>"`; an unimplemented op is a skip, not a
  failure; `checks/quality.md` is graded by a person or a model against real output;
  `checks/CHECKLIST.md` is ticked by hand against the running build; a pass is necessary,
  not sufficient. Say which wins when a check and the prose disagree. Also say which names are the receiver's to choose (provider strings,
  ids) and which are exact, so they don't rename a committed vocabulary or keep an
  incidental one.

### `COMMITMENTS.md`

- Open with what "the same" means (settled in Step 2): what a rebuild must match, what it is
  free to change, and which differences don't count.
- Interfaces and data shapes in neutral notation, with exact names where names matter
  (vocabularies, flags, status values, file formats — the places independent builds
  invent incompatible variants).
- Invariants and state rules, stated precisely.
- **Must-never** list, each with a one-line reason.
- Tag each commitment with its source (`test`, `code`, `docs`, `history`, `author`) and
  mark any you inferred without direct evidence as `(inferred)`.
- Name the checks that assert each commitment, by id. A check proves one point of a
  sentence, not its whole extent. Where a commitment says more than its checks assert, or
  has no check at all, mark that part `(unchecked)`. Unchecked sentences are where a seed
  is most often wrong about its own original, so keep them few.
- Where the author withheld exact tuning, state it as a range or a relationship ("rises
  from about 5% at the easiest to about 30% at the hardest"), not as the exact value.
- No paths, file names or function names from the original: the receiver never sees the
  repo, and they anchor the rebuild to its structure.

### `examples/`

Concrete cases, derived from real behaviour:

- Prefer translating existing tests into neutral input → expected-outcome form.
- Where safe, **run the original** to record outputs (read-only operations, fixtures,
  sandboxed temp dirs — never against the author's real accounts or data without asking).
  Isolate it first, as Step 5 describes.
- Include edge cases and failure cases, not only happy paths.
- For interactive or agentic behaviour, include short traces: situation → what it did →
  why that was right.
- For data- or content-driven projects, include a **small real sample** of the data (within
  the disclosure level the author chose), large enough for the core to be built and checked
  against it. Check that it's sufficient: a quick throwaway implementation should be able
  to produce valid output from it.

### `checks/`

Make the examples checkable against *any* build:

- `checks/vectors.json` — deterministic cases asserting properties, not exact output where
  exact output is incidental (e.g. "contains X", "state is Y", "rejects"), so they survive a
  different implementation.
- `checks/ADAPTER.md` — the one contract a build implements to be checked. Pick the shape
  that fits the project:
  - **One-shot behaviour** (a function, a transform, a generator): a command that takes a
    case as JSON on stdin and writes the result as JSON on stdout.
  - **Behaviour that lives in sequences** (a service, a queue, a daemon): a call left
    waiting while another arrives, a limit that applies over time, state that must survive
    a restart. One case in, one result out can't express these. Here the adapter only
    starts the build in a safe local configuration, says how to reach it, and answers a few
    control messages (restart, an injected outside event). The runner then drives the
    build's own committed interface with multi-step scenarios: ordered steps, calls left
    running and joined later, values saved from one response and used in the next.

  Say in `ADAPTER.md` which commitments the adapter can't reach (start-up validation,
  retention, log lines). Give each one a control message, or mark it `(unchecked)`.
- `checks/run.py` (or `.sh`) — a small, dependency-light runner: `run.py --adapter "<cmd>"`.
- `checks/quality.md` — for judgment-heavy areas: a rubric plus labelled good and bad
  examples, meant to be graded by a person or a model.
- `checks/CHECKLIST.md` — properties no automated check can see (deployment, security
  boundaries, UX feel), as a manual list.

- Where the project produces output (generated data, a catalog, reports), give the checker a
  mode that checks **existing output** without an adapter, so the author's shipped output
  can be checked directly.

Keep checks honest: *a failure is a real deviation; a pass is necessary, not sufficient.*

### Writing with subagents

Write the seed yourself by default; the rule from Step 1 applies here too, including asking
the author first. For a seed too large for one writer, split the writing by area (e.g. core
rules + their checks; data + quality + its checker). Give each subagent exact ownership of specific files, so no two write the
same one; have them put shared sections as fragments in a scratch directory; then assemble
`COMMITMENTS.md` and `ADAPTER.md` yourself. **After each subagent returns, verify that every
file it reports writing actually exists at the expected path** and is non-empty. Give
subagents absolute paths; relative ones can land in the wrong directory, including the
author's repo. If a file is missing, look for it elsewhere (and move it out of any repo),
or write it yourself from the evidence. Some agents refuse file writes from subagents; have
those return the content as text and write the file yourself.

## Step 5 — Self-check

1. **The original must pass its own seed.** Record `git status --short` in the author's repo
   first. Write an adapter for the author's code in `seed/adapter/` (it imports their code,
   so it belongs beside it, and it lets them re-run `checks/` later) and run
   `seed/publish/checks/`. Also run any output checks against the author's real shipped
   output. **Re-run these yourself**; don't rely on a subagent's reported result. Afterwards,
   diff `git status` again: the only change in the author's repo must be `seed/`.
   Installing or building to make the adapter run can rewrite lockfiles or workspace config —
   revert anything else that changed and mention it in the review.

   **Isolate the original before you run any of it.** First find out how it locates
   credentials and endpoints: environment variables, config files in the home directory,
   defaults built into a CLI. A tool that falls back to a config file reaches the author's
   live system the moment its variables are unset. Run it with an empty temporary home
   directory, only the environment variables you set, and loopback addresses. Have the
   adapter compose the parts it needs around test doubles; never start the production
   entry point.
2. **Triage every failure**. It is one of three things:
   - **The seed is wrong** (usually a rule taken from stale docs) → fix the seed.
   - **An accepted exception** → record it as an explicit, reasoned waiver, never a silent skip.
   - **A bug in the author's project** (the code breaks its own stated rule) → keep the rule,
     waive the case for the self-check, and report it to the author as a finding.
3. **Prove the checks can fail.** Vectors derived from the original's behaviour will pass
   against it by construction. So mutate something (bump an expected value, break one rule
   in a copy of the output) and confirm the checks catch it. A check that can't fail proves
   nothing.
4. **Optional blind regrow** (offer it; it costs time and tokens; needs subagent support, or
   a separate fresh agent session): start a fresh agent that
   may read *only* a copy of `seed/publish/` in an empty directory, has no web access to the original, and
   builds the core stages in a different stack. A builder running a different model from
   the one that wrote the seed is the stronger test. Keep the copy it saw, its brief and
   the original's commit: you will edit the seed afterwards, and without them nobody can
   re-read the run.

   Run the checks on the rebuild. A pass shows little, because the builder had the checks
   while it built. To find the gaps, compare the rebuild with the original on probes the
   seed didn't write:
   - A second fresh agent writes the probes from the original's code and tests: inputs
     only, no expected values. Of the seed it may read the check format and the adapter
     contract, nothing else, and it invents its own fixture names. Ask for probes of
     behaviour no test covers as well as replays of the tests.
   - Write down what the comparison ignores (ids, timestamps, wording) before you run it.
     Run every probe against the original twice and drop any that disagree with
     themselves. Then run them against the original and the rebuild.
   - Each difference is one of three things. **The seed said something untrue** → fix it.
     **The seed was silent** → add a commitment, an example or a check, or say it's the
     builder's choice. **The seed was right and the rebuild wrong** → add the check that
     would have caught it.
   - Report the probes of untested behaviour on their own. Replays of the original's
     tests agree almost by construction when the seed's checks came from the same tests.

**When a gap log comes back**, from the blind regrow or from a real receiver, treat it as the
seed's bug list. Test each low-confidence guess against the original, then amend the seed:
a commitment, an example, a check, or a plain "yours to choose".

## Step 6 — Disclosure review

Before calling the seed done, check it for leakage and show the author what it reveals:

- Scan `seed/publish/` for secrets, tokens, keys, emails, internal hostnames, customer or
  personal data (grep common secret shapes; check examples recorded from real runs especially).
- Flag any passage that is code or a prompt in disguise (long verbatim strings, step-by-step
  mirroring of a specific function).
- Confirm nothing from the Private pile appears.
- Scan for wording left over from how the seed was put together: references to fragments,
  drafts, other writers or scratch files. The receiver sees one folder.
- Check that no vector or example asserts a literal the prose calls the receiver's to
  choose (a marker text, a setting name inside a message). Otherwise the builder finds the
  checks demanding what the commitments call free.
- **Verify the review's own claims the same way.** Every "withheld" or "described by role
  only" statement in the disclosure table is a claim about the seed; grep for each name
  (vendors, hostnames, people, places) before writing it down. A vocabulary that names a
  vendor is a disclosure to list, not to deny.

Write the review to `seed/REVIEW.md` — beside `publish/`, never inside it. It maps where
sensitive material lives in the author's repo, which is fine in that repo (it already holds
everything the review points at) and never fine in the seed. Put the mapping from each
example and vector back to the original test or `file:line` in `seed/sources.md` (those
citations must never appear in `publish/`). Summarise the review in the conversation too; the
author reads it before anything is published. It covers:

- What the seed discloses, section by section, at a glance.
- What was deliberately left out (incidental and private), so the author can pull more in.
- Commitments marked `(inferred)` that the author should confirm, and the docs-vs-code
  disagreements where the seed followed the code.
- Commitments marked `(unchecked)`, with a count. The self-check says nothing about these.
- The seed's size beside the size of the source and tests it describes, prose and checks
  separately, and what is driving it.
- Self-check results, waivers, and known gaps (say plainly if the blind regrow wasn't run:
  the self-check shows the seed is *consistent* with the original, not that it's *enough*
  to build from).
- **Findings about the project**, kept short: bugs and stale docs you came across, by
  location. The job is the seed, not an audit. Don't go looking for these, and don't spend
  time confirming or expanding them unless the author asks.
- Sensitive material found in the repo itself (e.g. personal data committed in docs), by
  location.

Clean up before finishing: remove caches (`__pycache__`, build output) from `seed/publish/`;
delete conversion scripts and fragments. In the author's repo, `git status` should show
`seed/` and nothing else. Whether to commit `seed/` is the author's call; nothing in it is
unsafe in their own repo.

Then offer to **publish**, needing the author's explicit yes after they've read the review:
copy `seed/publish/` to a temporary directory, `git init` and commit there, and
`gh repo create --private --source . --push` (private by default; the author makes it public
when they choose). The copy keeps a nested repo out of the author's project. Never push
before the review has been shown and the author has said yes.

Finish by telling the author, in a few lines: what the seed covers, what the self-check
showed, what needs their confirmation, that a short list of findings is in the review, and
that `seed/publish/` is complete and releasable as it stands.
