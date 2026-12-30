# claude-code-discipline

**A working contract between a planning chat, a coding agent, and a human who never has to
read a diff.**

*For anyone running a coding agent from a separate planning chat.*

*Want it in your own repo? Paste [`ADOPT.md`](ADOPT.md) into a Claude that can see the repo
and it sets the agent's side up for you.*

Four pieces, all plain Markdown:

- **`CLAUDE.md.template`** — what the coding agent reads at the start of every session: scope
  walls, the real commands, the gates that exist (and the ones that don't), standing
  behaviors, and the **handback contract** — a fixed block every session ends with.
- **`BOX.md`** — how the planning chat writes a task for the agent: a number, key or no key,
  hazards before steps, the platform facts read first, what the human runs at the keyboard
  first, scope as actions, the negative control, docs by filename, acceptance as
  observables, stops as steps, commit rules and the signing key written out. A second,
  shorter shape is for a box that only reads.
- **`FEEDBACK-LOOP.md`** — how the planning chat reads what comes back, and everything the
  human is never asked to do.
- **`SHIP-CHECK.md`** — what the agent runs on its own output before the handback is written,
  so the handback's sentences are reports rather than feelings: reproduce a defect before
  fixing it, show every guard refusing, name what did not apply. It also lists the checks a
  repository carries on what it builds, serves and deploys.

Plus **`ADOPT.md`**, one prompt that installs the agent's side in any repo, and two Claude
**skills**: `skills/coding-agent-discipline/` for the planning chat's side, and
`skills/ship-check/` for the agent's pre-ship check.

## How this fits with the other two

Three repositories, same work, different job:

- **Coordination** — [vault-relay](https://github.com/fightingforsidewalk/vault-relay): how several chats on one project reach each
  other without you carrying the messages between them. Its first version,
  [claude-relay](https://github.com/fightingforsidewalk/skill-claude-relay), is still available.
- **The record** — [canonical-tracker](https://github.com/fightingforsidewalk/skill-canonical-tracker): one record as the truth, every derived
  view patched from it, and a check that fails when they disagree.
- **Execution** — [claude-code-discipline](https://github.com/fightingforsidewalk/claude-code-discipline): how a coding agent works on its own and
  reports back in a form you can check without reading the diff.

This repo is the execution one. Each works on its own; together they cover a project from
the first instruction to the last commit.

---

## The problem

A coding agent that is asked to "fix the thing" will fix the thing and tell you it's fixed.
What it will not tell you, unless the contract demands it, is that it also changed a second
file, that the test count went down by one, that it noticed the deploy pipeline does
something the docs don't say, or that it broke something and quietly repaired it on the way.
All four of those are the information you actually needed.

The contract here came out of running one agent under a planning chat on a real product.
Every line is there because something went wrong without it. The centerpiece is the
**handback** — a fixed block every session ends with, whose numbered **Surprises** are the
part that matters — and the rule that makes it work: **flag, don't silently decide.**

## What a handback looks like

```
=== HANDBACK → planning chat ===
Task:          12. Bump qs per compliance ruling — two dev-chain advisories
Status:        done
Files changed: 1. package-lock.json — qs 6.15.3 → 6.16.0. NO package.json changed.
Build+tests:   typecheck exit 0 · build exit 0 · 134 passed 0 failed · core file in diff? NO
Git:           779f42c — pushed, verified on origin/main.
Deploy:        Push fired the frontend auto-deploy; qs is not in the shipped bundle; output unchanged.
Verified:      1. Audit layer, observed — the two advisories GONE; the accepted chain still
                  present, byte-identical.
NOT verified:  1. Nothing rendered. No behavioral check exists here, and I claim none.
Next:          nothing.
Surprises:     1. qs lives in ONE workspace, not the three the box allowed for.
               2. The accepted-chain alerts were dismissed DURING this box by someone else —
                  "0 open alerts" now means accepted, not remediated.
Sensitive changes:
  package-lock.json | qs 6.15.3 → 6.16.0 | decides which code is installed |
  full audit; version diff against HEAD | not a guard
=== END HANDBACK ===
```

Surprise 2 is the whole reason the format exists. `examples/handback-example.md` has the
full version and what the planning chat did with it.

## The rules that carry the weight

- **Weigh the hazards before writing anything.** A box says, before its steps, what the
  change exposes and what must never enter the repository, and names every stop gate in one
  place.
- **Flag, don't silently decide.** Anything the task did not anticipate is numbered under
  Surprises. Silently skipping and silently doing extra are equally wrong.
- **Prove at the layer that enforces.** "The handler rejects it" is not "the database refuses
  it." Name the layer you reached and claim only that one.
- **A behavioral check, or "none" with a reason.** "Build succeeded" is never the check.
- **Say how you know, and what you did not check.** Each claim is observed, read in code or
  configuration, or inferred, and says which. The handback has a line for what was not
  verified.
- **Show that the tests can fail.** Break the change on purpose, name the check that fails,
  restore. A test that cannot fail proves nothing, and neither does a refusal of something
  that would have failed anyway.
- **A test does not depend on the machine's speed.** No race against the real clock; a time
  limit exists to catch a hang and sits at least ten times above the time measured.
- **Never name a gate that does not exist.** A criterion naming a linter in a repo with no
  linter closes on nothing, indistinguishably from passing. And a gate that fails *softly* is
  worse than one that is missing — it prints something reassuring on the way past.
- **Know what the repository publishes.** If the repo root is the document root of a deployed
  site, every file an agent adds is served on the internet by default. Check what a URL returns
  rather than what the config says it should.
- **Never reproduce a secret.** Not in chat, not in a file, not in a handback. Secrets are named
  by where they live, never by value.
- **A finding is counted, never quoted.** A task that looks for a path, a name or a secret
  reports whether, in which kind of file, and how many times.
- **Stops are hard.** "Show the SQL and wait" survives "let it rip." What the rules file says
  stops for review wins over an instruction to commit.
- **Dependencies wait, and no machine merges them.** A new release is taken once it is seven
  days old, because most poisoned releases are caught and pulled within days. The only
  exceptions are a fix for a published advisory and the owner's own release, its tag
  verified as signed by the owner's own key.
- **Commits and tags are signed with the human's key.** The agent never touches signing
  configuration; if signing fails, it stops and reports. Where a box names the project's
  key, any other key stops before the push.
- **Enforce what signing promises.** Signing makes commits verifiable; a branch rule makes
  main refuse anything else. See it refuse an unsigned push before trusting it.
- **Check the signer, not just the signature.** The optional higher tier: a list of trusted
  keys in the repository, and a check on every push that each commit is signed by one of
  them. It marks a push red and cannot block it.
- **A check that runs from the repository cannot guard itself.** Before a deploy or release
  script runs, the human verifies the tag and every commit since the last deployed tag on
  their own machine, from their own list of keys.
- **Committed is not applied.** Configuration kept as code that nobody has applied is
  reported as "committed, not applied; proof owed", and gets a tracked item the same day.
- **A model of a third party proves the calling code, never the third party.** The vendor's
  own tool decides, and the handback says which of the two ran.
- **Self-caught errors are reported, not cleaned away.** The near-miss is information.
- **A Docs line is a claim to verify, never a receipt.** The planning chat checks on disk.
- **Prohibitions are actions, not roles.** *"Write nothing under `docs/system/`"* is checkable
  from the agent's seat; *"that belongs to another chat"* is not.
- **Only the human mints identifiers.** A handback header is not an identifier. A box number
  comes from the planning chat, and the agent repeats it and never assigns one.
- **The ask is the last thing trimmed.** Every reply that needs the human ends with a
  numbered *Needs you* list.
- **Reproduce before you fix.** A green result after the fix cannot tell "the guard works"
  from "the defect was never there". Show the red step, then the fix, then the refusal, and
  say which sections of the check did not apply rather than reporting a bare "clean".

## Where this sits, and its limits

Larger organizations do not make the developer's machine trustworthy; they move the check
off it:

- the code host enforces branch rules: signed commits, a second reviewer, no history rewrite
- builds run on fresh throwaway machines
- deploys come only from a pipeline with short-lived credentials
- the shipped artifact is signed, with a record of how it was built (Sigstore and SLSA are
  the usual names), and checked at the point of deployment
- two people for anything that matters
- hardware keys that need a touch to sign

For one person working with AI agents, this package is the honest substitute, not the same
thing: signed commits, with unsigned ones refused by host rules where the plan allows; the
outside check at the human's keyboard; agent sessions with no credential, confined to one
repository; and release immutability.

When a team forms or a paid plan arrives, take the enterprise layers: host-enforced rules
everywhere, and deploys moved off the laptop.

Its limits, stated plainly. It is long and asks a lot before it gives back; the template
names the rules the others lean on. It has been run by one person with two AI chats, and
whether it holds for a team is untested.

If you adopt it and get stuck, open an issue and say where: a stranger's confusion is the
measure that counts.

## Quick start

1. Open a Claude Code session in your repo and paste the prompt from [`ADOPT.md`](ADOPT.md).
   It reads the stack, fills the template, shows you the diff, and proves the contract with
   one handback about itself.
2. Give your planning chat the skill in `skills/coding-agent-discipline/` (or paste its
   `SKILL.md` into the project instructions).
3. Write the first box from [`BOX.md`](BOX.md). Read the first handback with
   [`FEEDBACK-LOOP.md`](FEEDBACK-LOOP.md) open.
4. When a handback says a defect is fixed or a guard works, expect the shape in
   [`SHIP-CHECK.md`](SHIP-CHECK.md): the red step, the refusal, and the sections that did
   not apply.

## Layout

```
README.md
ADOPT.md                      the prompt that installs the agent's side in a repo
CLAUDE.md.template            scope · stack · commands · architecture · database · deploy gates ·
                              sources of truth · standing behaviors · handback contract
BOX.md                        how to write a task for the agent, with an example
FEEDBACK-LOOP.md              how to read what comes back; what the human never does
SHIP-CHECK.md                 the agent's check on its own output before the handback, with the reasoning
examples/handback-example.md  a real handback and its disposition
examples/signers.yml          a workflow that checks every commit is signed by a trusted key
skills/coding-agent-discipline/SKILL.md   the planning chat's side, as a Claude skill
skills/ship-check/SKILL.md    the agent's pre-ship check, as a Claude skill (the canonical short form)
LICENSE                       CC0 1.0
```

## What is new in 1.3.2

The adoption prompt and the Updating box now read the package at a release tag and write
nothing outside the adopting repo, and they keep the copied ship-check skill out of a
`.gitignore` line that ignores all of `.claude/`.

## What is new in 1.3.1

The last British spellings are gone from the prompts, boxes and examples people copy, and
the ship-check skill's item 5 now says a change's own tests are shown able to fail.

## What is new in 1.3.0

Eight changes to how tests are written and read, and one new section here.

- **The template** says a test of a guard first shows the attempt succeeding without the
  guard, and adds a rule: a test does not depend on the machine's speed.
- **The ship check** says a new test that waits is run once on a busy machine, a shared
  setup fails once and keeps its cause, a stand-in for a program behaves toward its caller
  as the real one does, and tests do not read the machine's own configuration.
- **The feedback loop** says a slow or flaky test is measured before it is changed.
- **The box** says a test over every point in a sequence is a loop, with the count handed
  back.
- **This file** gains "Where this sits, and its limits".
- **Spelling** is American throughout the prose and the box shapes.

## What is new in 1.2.0

Twenty-two changes, after an outside review and more use.

- **The box** gains four lines: Reads first, Keyboard first, an optional numbered Decisions
  list, and Signing key. It gains a second shape for a box that only reads, and rules for
  one box at a time in a repository, a credential's new scope, a scan list of private
  words, and committing another box's prepared work.
- **The handback** gains a fourth Deploy state, "committed, not applied; proof owed", and
  two to five plain sentences above the block.
- **The template** says which standing behaviors the others lean on and that all are meant
  to be kept, no longer sends the agent to a file it will not have, and adds three rules: a
  model of a third party proves only the calling code, a gate is never run a third time,
  and the owner's own signed release may skip the dependency wait.
- **The ship check** says more about steps run at the keyboard (hidden reads, helpers,
  rotating a credential), about a gate that must fetch a third party's file, and about
  publishing a repository whose history was cleaned.
- **Adoption** gains release settings and the outside check under Repository settings.

To update a repo that already adopted an earlier version, run the box in
[`ADOPT.md`](ADOPT.md) under "Updating a repo that already adopted it".

## License

[CC0 1.0](LICENSE) — public domain, no attribution required. Change the line names, keep the
Surprises section, and if an agent ever surprises you in a way this contract did not catch,
that is a new line for the standing behaviors — add it with the date and the incident, the
way every line here was added.
