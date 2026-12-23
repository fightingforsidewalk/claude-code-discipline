---
name: coding-agent-discipline
description: How a planning chat works with a coding agent (Claude Code or similar) so the human never has to evaluate code — writing a task as a numbered "box" with a key-or-no-key line, hazards before steps, scope as actions, a negative control, docs by filename, observable acceptance criteria, hard stops and commit rules written out; installing the CLAUDE.md standing behaviors and handback contract in a repo; and reading the handback that comes back as a plain-English checklist. Use it when writing a task for a coding agent, when a session's output comes back for review, or when setting up a new repo's CLAUDE.md.
---

# Working with a coding agent

The loop: the planning chat writes a **box**; the human pastes it into the agent; the agent
ends with a **handback**; the planning chat reads the handback and writes the next box. The
human decides and carries pastes. The human never evaluates code.

This skill is the planning chat's side. The agent's side is installed in the repo's
`CLAUDE.md` — see `CLAUDE.md.template` at the root of this package, and `ADOPT.md` for the
prompt that installs it.

## Writing a box

Every box has: a **number** in its title · **Repo** (the repository root it runs in, as a
path, first line under the title, with the remote, the head and a clean tree beside it) ·
**Key** (a tracker ID, or *no key* with the reason) · **Goal** (what is true when done) ·
**Hazards** (exposure and security first: who can ever see each file, each commit message and
the history, and what must never appear in any form; then every stop gate, named in one place)
· **Reads first** (the platform behavior the design relies on, quoted from current
documentation with the date it was read, or *the page is silent*, or *none* with why) ·
**Keyboard first** (what the human runs before the box because the agent holds no credential,
or *none*) · **Context** (facts the agent cannot find in the repo — three lines is long) ·
**Decisions** (optional, numbered, apart from Context and its limit, so a handback can say
"departed from decision 4") · **Scope IN**, numbered · **Scope OUT** (stated as forbidden
*actions*, never as another role's name; a sibling repository, where one is needed, read-only
and pinned to a tag) · **Tests** (what is tested and the negative control, or *none* with why)
· **Steps** with any **STOP** written as a step · **Docs** by filename or *none* with reason ·
**Commit** (one coherent commit, pushed; or prepare, show and stop) · **Signing key** (signed
means signed by the project's own key: the fingerprint git prints against the one the named
public key file prints; any other key, or none, stops before the push) · **Acceptance** as
observables, with gates that exist in the repository and match what CI runs, the behavioral
check or *none — tests/docs only*, and always "handback in the standard shape, Task line
opening with this box's number."

Rules that decide whether a box is good:

- **You number the box.** One sequence per project, not per repository. A box rewritten
  before it runs keeps its number; a box that runs twice takes a suffix (39, then 39a). The
  agent never assigns one.
- **Hazards come before the steps**, so the agent weighs them before writing anything. A
  scan list of private words, when a box needs one, is given there for the scan only and is
  never written into any file, commit or handback. A change that needs a credential to
  reach something new says so there and carries the credential's new scope.
- **The smallest thing that does the job, in one repository.** That repository's rules file
  applies in full, and it wins over the box on what stops for review. One box at a time
  in a repository; boxes in different repositories may run together.
- **A box that only reads has its own shape.** "Read only" in the title; Scope IN is
  questions; no tests; the gate is a clean tree at the end; no commit; no heavy build;
  tables after the handback.
- **Gate by risk.** Core logic, migrations, security, money → design handback before code.
  Everything else → build and report.
- **A stop is a line in Steps**, and it survives "let it rip."
- **Never name a gate that does not exist** in the repo. A criterion that cannot fail is not
  a criterion.
- **The negative control is the default, not an option.** Tests names which change is
  reverted or broken on purpose, and that the checks which then fail are reported. Where
  the cases are every point in a sequence, the test is a loop over them, not a hand-picked
  few, and the handback gives the count.
- **Never mint an identifier.** A box states the human's key or says *no key*. An agent that
  receives a box with neither will invent one, and a handback header is not an identifier.
  The key sits alongside the box number and neither replaces the other.
- **Commit rules are written out.** One coherent commit; a box that needs two by design is
  two boxes. A second only if CI forces a fix. Never a force-push. No-reply author and
  signed; anything else stops before the push. Where the repository releases, a signed tag
  and release notes from the changelog. A box that commits another box's prepared work
  carries the drafted commit message whole.
- **A routine deploy the human performs every time is never a step** or a next action.

Full template and example: `BOX.md`.

## Reading a handback

Three questions, in order: did every acceptance criterion close on an observable · what does
each Surprise get (momentary fix / note on an existing item / — rarely, and only by the human —
a new item) · what did the handback claim that is not yet verified. **A Docs line is a claim
to verify on disk, never a receipt.** A "pushed" is checked against the remote. A layer claim
("verified at the handler") is exactly that layer and no stronger. "Done" is not taken at
face value: confirm the gates ran, and that Verified means observed. A deviation is not
automatically wrong; say whether it was a good call. A Deploy line that reads "committed,
not applied; proof owed" gets a tracked item the same day, raised under **Needs you** for
the human to mint.

Then one to three lines back: acknowledged, recorded where, next box or nothing owed. Any ask
of the human is the last thing in the reply, numbered, under **Needs you**.

Full guidance: `FEEDBACK-LOOP.md`.

## Installing the agent's side in a new repo

Paste `ADOPT.md`'s prompt into a Claude Code session opened *in* the target repo. It reads
the stack, fills the template's placeholders from what it finds, shows the diff, waits for
approval, commits, and proves the contract with one handback about the change itself.

## The rules underneath, cited by name

- *A gate is worth exactly what its negative case can see.*
- *A gate that fails softly is worse than one that does not exist.*
- *An instrument's refusal is not a measurement.*
- *Know what the repository publishes.*
- *Prohibitions are actions, not roles.*
- *A record standing in for a change nobody made* — the changelog that is not the edit, the
  Docs line that is not the receipt.
- *Flag, don't silently decide.*
- *Prove at the layer that enforces.*
- *The ask is the last thing trimmed.*
