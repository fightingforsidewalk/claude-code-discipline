# Writing a box — the task you hand a coding agent

A **box** is one self-contained task for a coding agent: everything it needs to do the work,
the boundaries it must not cross, and the exact shape of what comes back. The planning chat
writes it; the human pastes it into the agent; the agent ends with a handback (see
`CLAUDE.md.template`). A box is one copy-pasteable block. Nothing is implied — if it matters,
it is written.

## The shape

```
=== BOX <number>: <short title> ===
Repo:       <absolute path of the repository root this box runs in, e.g. ~/code/my-app>
            remote <name> · head <commit, or "origin/<main> after a pull"> · tree clean.
            Stop on a mismatch.
Key:        <tracker ID> | no key — <why: momentary fix / note on <ID> / not deferred>
Goal:       <one or two lines — what is true when this is done>
Hazards:    Exposure and security: <who can ever see each file, each commit message and the
             history, judged by where it will end up; what the change touches for security;
             what must never appear in any form; where the change needs a credential to
             reach something new, the credential's new scope>
            <where the box needs a scan for private words: the list, marked "for your scan
             only; never write it anywhere">
            Stop gates: <every STOP in Steps, and every condition under Commit and Signing
             key that stops before a push, named here in one place>
Reads first: <the platform behavior the design relies on, quoted from current
             documentation with the date it was read> | the page is silent — <on what> |
             none — <the design relies on no platform behavior>
Keyboard first: <what the human runs before pasting the box, because the agent holds no
             credential: a private fetch, a token read> | none
Context:    <the two or three facts the agent needs and would not find by reading the repo:
             the decision behind this, the ruling that constrains it, the file that owns the fact>
Decisions:  <optional: 1. the rulings the work follows, numbered, when there are more than
             Context holds>
Scope IN:   1. <exactly what changes, numbered: files / modules / behaviors>
Scope OUT:  <what it must not touch, stated as ACTIONS not roles: "write nothing under
             docs/system/" — never "that belongs to the review chat">
            <a sibling repository, where one is needed: "you may read ../<repo> at tag vX;
             never write to it">
Tests:      <what is tested, and the negative control: which change is reverted or broken, and
             that the checks which then fail are reported> | none — <why, and what stands in>
Steps:      1. <...>
            2. <...>
            STOP — <show X and wait for approval>   ← only where a gate demands it
            3. <...>
Docs:       <every document to change, by filename — the change> | none — <reason>
Commit:     one coherent commit, pushed | prepare, show and stop
            <a second commit only if CI forces a fix; never a force-push; no-reply author and
             signed, anything else stops before the push; where the repository releases, a
             signed tag and release notes from the changelog>
Signing key: <signed means signed by the project's own key. `git log -1 --format='%G? %GK'`
             prints G and the fingerprint that `ssh-keygen -lf <public key file>` prints;
             for a tag, `git tag -v <tag>` names the same fingerprint. Read only that public
             file. Any other key, or none, stops before the push.>
Acceptance: - <an observable: an endpoint that now rejects what it used to accept; a test
               count; a field that now appears>
            - <gates: only commands that exist in this repository and match what CI runs>
            - <the behavioral check for the deploy, or "none — tests/docs only">
            - handback in the standard shape, Task line opening with this box's number
=== END BOX ===
```

## The rules

- **Numbered by the planning chat.** Every box a planning chat hands the agent carries a
  number: one sequence per project, not per repository. A box rewritten before it runs keeps
  its number. A box that runs twice takes a suffix (39, then 39a). The handback's Task line
  opens with that number. The planning chat assigns it and the agent never does; a box that
  arrives without one is run without one.
- **Repo first, always.** The first line under the title names the repository root the box
  runs in, as a path, with the remote, the head and a clean tree beside it. The agent checks
  them before its first command and stops on a mismatch. It removes the commonest silent
  failure, a box run in the wrong clone or a sibling repo, and it is how the agent knows the
  paste is a task for this repo, so the box needs no further preamble to be acted on.
- **Key or no key, stated.** A box that names no key invites the agent to invent one. "No key"
  is a valid answer and must be written; the reason says which disposition it is. The key
  sits alongside the box number and neither replaces the other: the number says which box
  this is, the key says which work item it serves.
- **Hazards come before the steps.** The section opens with exposure and security: who can
  ever see each file, each commit message and the history, judged by where it will end up,
  what the change touches for security, and what must never enter the repository in any
  form. The agent weighs it before writing anything. The same section names every stop gate
  in one place, alongside the STOP lines in Steps.
- **A scan list is for the scan only.** Where a box needs the agent to scan for private
  words, the list is given under Hazards, marked as for the scan only, and is never written
  into any file, commit or handback; the handback gives counts. A list of what must not be
  published is itself something that must not be published.
- **A new reach names its credential.** A change that needs a credential to reach something
  it could not reach before (a view, a dataset, a bucket, a host) says so under Hazards and
  carries the credential's new scope. The rotation is then planned, under Keyboard first,
  and not found by a refused apply partway through.
- **Reads first: the platform fact, quoted and dated.** Where the design relies on how a
  platform behaves (a plan limit, a default, what an API answers), the box quotes the
  current documentation and the date it was read. Where the documentation does not say, the
  box says "the page is silent" and on what, so the agent treats the behavior as unproven
  and tests it. A platform fact from memory is the commonest wrong premise, and these move.
- **Keyboard first, or none.** The agent holds no credential, so whatever needs one (a fetch
  from a private remote, a token read) is run by the human before the box is pasted, and the
  box says what. The agent never runs those steps; if what they should have left behind is
  missing, it stops. "None" is an answer and a missing line is not: both lines are always
  present, so a box cannot find out halfway that it needed a credential.
- **The smallest thing that does the job, in one repository.** A box works in the one
  repository its Repo line names. That repository's rules file applies in full, and it wins
  over the box on what stops for review.
- **One box at a time in a repository.** Two boxes in one repository share a working tree
  and a head, so each one's Repo check and clean-tree gate would read the other's work.
  Boxes in different repositories may run together.
- **A sibling is read-only and pinned.** Where the work needs another repository, the box
  names it, read-only, at a tag: *"you may read `../<repo>` at tag `vX`; never write to
  it."* That is checkable from the agent's seat in the same way Scope OUT is.
- **Gate by risk.** Core logic, migrations, security, and money get a design handback *before*
  code — the plan shown and ruled on first. Everything else builds and reports. A box says
  which it is.
- **Stops are written as stops.** "Generate the migration, show the SQL, wait" is a line in
  the Steps, not a hope in the Context. It survives "let it rip."
- **Prohibitions are actions, not roles.** An instruction must be checkable from the seat of
  whoever must obey it. *"Write nothing under `docs/system/`"* the agent can verify against
  the path it is about to write. *"The review chat owns that"* asks the agent to first know
  who it is.
- **The negative control is the default, not an option.** Tests names what is tested and the
  control: which change is reverted or broken on purpose, and that the checks which then fail
  are reported. A test that cannot fail proves nothing. A box with no control says "none"
  and why. Where the cases are every point in a sequence (each write, each byte, each
  step), the test is a loop over them, not a hand-picked few, and the handback gives the
  count: the point nobody picked is where it breaks.
- **Docs impact is enumerated by filename**, or stated as none with the reason. "Update the
  docs" is not an instruction. A box that names a doc the agent must not write says who
  writes it instead — the agent reports the change, a human makes it.
- **Acceptance criteria are observables.** Never "works correctly"; never a gate that does
  not exist in the repo (see the no-phantom-gates line in CLAUDE.md). Gates are only commands
  that exist in the repository and match what CI runs. A criterion that cannot fail is not a
  criterion.
- **Commit rules are written out.** One coherent commit, or "prepare, show and stop"; a box
  that needs two commits by design is two boxes. A second commit only if CI forces a fix.
  Never a force-push. The author is the no-reply address and the commit is signed; anything
  else stops before the push. Where the repository releases, a signed tag and release notes
  from the changelog.
- **A box that commits another box's prepared work carries the drafted commit message
  whole.** The session that made the change is gone, and the one committing it cannot
  describe work it did not do.
- **Signed means signed by the project's own key.** The Signing key line names the public
  key file. The agent compares the fingerprint git prints for the commit, and for a tag,
  with the one that file prints, and reads only that public file. Any other key, or none,
  stops before the push: a signature only says that some key signed.
- **The box does not narrate.** Context is facts the agent cannot find in the repo; it is not
  the story of how the decision was reached. Three lines is a long Context.
- **Decisions may be numbered apart from Context.** Where the work follows more rulings than
  Context holds, they go in a numbered Decisions list of their own. The three-line limit
  applies to Context alone, and the numbers let a handback say "departed from decision 4".

## The read-only box

A box that only asks questions has a second shape. It changes nothing, and the lines about
changing things say so in place:

```
=== BOX <number>: <short title> (read only) ===
Repo:       <as above>
Key:        <as above>
Goal:       <what the human knows when this is done>
Hazards:    Exposure and security: <what the answers may contain, and who reads the handback>
            Stop gates: none in Steps; a tree that is not clean at the end stops the box:
             report what changed and clean nothing up.
Reads first: <as above>
Keyboard first: <as above>
Context:    <as above>
Scope IN:   1. <the questions, numbered, each answerable from what the agent may read>
Scope OUT:  write nothing: no file, no commit, no branch, no stash. No heavy build: <the
             commands too heavy for a question, by name>
Tests:      none — nothing changes, so nothing can go red. What stands in is each answer
            saying how it is known.
Steps:      1. <...>
Docs:       none — read only
Commit:     none — nothing is committed
Acceptance: - each question answered by number, saying whether it was observed, read or
               inferred
            - gate: `git status --porcelain` prints nothing at the end
            - handback in the standard shape, Task line opening with this box's number;
               tables go after the handback block
=== END BOX ===
```

- **"Read only" is in the title**, so the human and the agent both know before the first
  line that nothing is to be written.
- **Scope IN is questions.** Each is numbered and answered by number.
- **No tests, and the gate is a clean tree at the end.** `git status --porcelain` printing
  nothing is the one thing a read-only run can be held to.
- **No commit and no heavy build.** A build can rewrite tracked files and takes the machine
  for an answer that reading gives. With no commit, the box carries no Signing key line.
- **Tables go after the handback.** The block stays short enough to read in one pass, and
  the detail follows it.

## What the box must never say

- a check that does not run ("lint clean" in a repo with no linter)
- a routine deploy as a step or a next action
- "update the docs" without a filename
- a role name in place of a forbidden action
- "use your judgment" where a stop belongs

## Reading what comes back

"Done" is not taken at face value. Confirm the gates ran, and that Verified means observed. A
deviation is not automatically wrong; say whether it was a good call. Anything new the
handback surfaces is fixed now, noted, or deferred with a reason. `FEEDBACK-LOOP.md` has the
longer form.

## Example

```
=== BOX 12: bump qs per compliance ruling ===
Repo:       ~/code/my-app
            remote origin · head origin/main after a pull · tree clean. Stop on a mismatch.
Key:        no key — dependency bump ruled by compliance; joins no work item
Goal:       qs is at or above 6.16.0 everywhere it appears; nothing else moves.
Hazards:    Exposure and security: private repository; the lockfile decides which code is
             installed. No registry token, and no advisory text beyond its identifier, goes
             into the commit message.
            Stop gates: none in Steps; a commit that is unsigned, signed by any key but the
             project's, or whose author is not the no-reply address, stops before the push.
Reads first: none — the design relies on no platform behavior; the advisories are read
             from `npm audit` in step 1.
Keyboard first: none
Context:    Two moderate advisories on the dev-only chain. Compliance ruled bump-not-accept.
            A fix for published advisories, so the seven-day wait does not apply.
            The accepted chain under miniflare (sharp 0.35.2) must NOT move — it is an
            accepted risk with an entry in the register, not a fix target.
Scope IN:   1. package-lock.json at root and any workspace where qs resolves
Scope OUT:  write nothing under docs/ (report the versions; a human writes the register)
Tests:      the existing suite, unchanged. Negative control: the full `npm audit` before the
            bump is the red step; it must list the two qs advisories, and the handback says
            that it did.
Steps:      1. full `npm audit` (no scope flag) — record the two qs advisories
            2. locate every qs node with `npm ls qs` per workspace
            3. `npm update qs` where present; verify carets already allow it (no package.json edit)
            4. full `npm audit` again — the two qs advisories gone; nothing else changed
            5. verify miniflare's sharp byte-identical before/after
            6. build + tests; commit; push; verify hash on origin/main
Docs:       none — register entry is compliance's call and was ruled "no entry"
Commit:     one coherent commit, pushed; a second only if CI forces a fix; never a force-push;
            no-reply author and signed, anything else stops before the push
Signing key: signed means signed by the project's key. `git log -1 --format='%G? %GK'`
             prints G and the fingerprint that `ssh-keygen -lf ~/.ssh/my-app-signing.pub`
             prints. Read only that public file. Any other key, or none, stops before the
             push.
Acceptance: - `npm audit` shows the two qs advisories absent and the accepted sharp chain present
            - lockfile diff against HEAD shows qs as the only package that moved
            - behavioral check: none — dev-scoped lockfile change, no shipped output changed
            - handback in the standard shape, Task line opening "12"
=== END BOX ===
```
