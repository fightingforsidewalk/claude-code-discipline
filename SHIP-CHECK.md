# Ship check

**What the agent runs before code leaves its hands — and why the list is the small part.**

The loop in this package ends with a handback: the agent reports, the planning chat reads it
as plain English, the human decides. That loop rests on one assumption nobody states
out loud — **that the handback's claims are worth reading.** A handback saying "fixed, guard
added, tests pass" is four words of evidence and an unknown quantity of hope.

This document is the other side of that. It is the check the agent runs on its own output
before the handback is written, and it exists so the sentences in the handback are reports
rather than feelings.

The short form ships as a skill at `skills/ship-check/SKILL.md`; this file is the reasoning
behind it. Install the skill, or paste its checklist into the repo's `CLAUDE.md` under standing
behaviors. Either works. What matters is that it runs before the handback, not after the
human asks. The skill is the canonical list for the numbered sections; if the two ever
disagree there, the skill is right and this file is behind. The part headed "The checks a
repository carries" lives only in this file.

---

## Read this before you read the list

**Sections 1 to 4 below are commodity.** Do not build a shell string from input, parameterize
your SQL, allow-list then containment-check a path, do not commit secrets, ship a
`.gitignore`, write atomically. Every security checklist written this century has them and
they are not a contribution — they are here because a checklist with holes in the obvious
places is worse than no checklist, since it reads as complete.

**The part that earns its place is sections 5 and 6**, and specifically three ideas:

- **A check you ran silently is indistinguishable from one you skipped.** The result is stated
  in the reply, or the check did not happen.
- **A gate is worth exactly what its negative case can see.** Feed every guard the input it
  should refuse and *show the refusal*. A guard nobody has watched fail has not been proven to
  exist.
- **When fixing a defect, the order is the control.** Reproduce it first. Verify only after
  the fix and a green result cannot tell you whether the guard works or the hole was never
  there.

If you take nothing else from this document, take those three and throw the rest away.

---

## Why this belongs in a package about working with an agent

Because the failure it prevents is specific to this loop.

When a human writes the fix and a second human reviews it, the review is the check. In this
loop **the same party writes the code, tests it, and reports on it** — three roles, one
author, and the human at the end has explicitly agreed not to read the code. That
arrangement works right up until the report is the only artifact and the report is generous
about itself.

So the discipline has to move into the reporting. Not "be careful" — a list, run against the
final tree, with the result stated and the parts that did not apply named.

Two rules from `CLAUDE.md.template` do half of this already and are worth re-reading in this
light: *never name a gate that does not exist* (a criterion that cannot fail is not a
criterion) and *the handback's docs line is a claim to verify, never a receipt*. This
document is the same principle applied to the agent's own evidence.

---

## The check

**State the result explicitly in the handback**, and never as a bare "clean": what was
fixed, or "clean" followed by which sections did not apply and why. Section 6 says why the
bare word is useless.

### 1. Input that becomes something else

- **Input → filesystem path.** Restrict to `[A-Za-z0-9_-]+` (or the tightest set that works),
  then resolve the final path and assert it stays inside the intended base directory. Two
  layers — the allow-list *and* the containment check — never one. Test with `../../x`,
  `x/../../y`, `..`.
- **Input → shell command.** Never build a shell string from input. Argument lists, never
  `shell=True` with interpolated text. If a shell is unavoidable, quote every piece and say
  why.
- **Input → format string / regex / SQL / HTML.** Format-string evaluation on user text can
  read attributes; a regex built from input can backtrack catastrophically; SQL takes
  parameters, not interpolation; HTML gets escaped. Ask of every input: **what language does
  it land in?**
- **Input → file content that is also syntax.** If a file has structural markers — comment
  delimiters, fences, front-matter — refuse input containing them, or escape it.

### 2. Things that must not be in the files

- **Secrets.** No keys, tokens, passwords, connection strings, private hostnames. Reference
  secrets by location and rotation path, never by value. Grep for `key`, `token`, `secret`,
  `password`, `://`. A hit is reported as the file and the kind of finding, never the match.
- **Names**, when the artifact is for others: people, company, products, internal role names,
  local paths. Include the LICENSE holder line — a neutral holder unless attribution was
  asked for.
- **Unresolved placeholders.** `TODO`, `TBD`, `<your-handle>`, `example.com`. Fill them,
  remove them, or name them explicitly as the human's to fill. Never leave one that looks
  finished.
- **Session-specific paths** from wherever the agent was working.
- **Invisible characters written by accident.** Literal control characters, NUL, U+2028 and
  U+2029 can land in a file when tooling decodes an escape sequence that was typed as text.
  They are invisible in an editor and in a diff, and one careless edit removes them with
  nobody the wiser. Scan the final bytes for anything below `0x20` that is not newline or
  tab, plus `0x7F`, U+2028 and U+2029 — and in source, write them as escape sequences rather
  than literals.

### 3. Repo hygiene

- `.gitignore` present. Do not ignore folders the human's own data will live in.
- `LICENSE` present and its holder intentional.
- Every referenced file exists; README links resolve; a layout section matches the tree's
  visible files — dotfiles and repo housekeeping (`.gitignore`, `.editorconfig`, `.github/`
  and the like) are not listed there; a section number cited in one file exists in the other.
- **Front-matter parses.** A Markdown file with YAML front-matter goes through a parser
  before packaging, never an eyeball: a `description:` value carrying a colon-space is
  quoted, or YAML reads the colon as a nested key and a strict loader refuses the file.
- Scripts have a docstring or `--help` matching what they do **now**, not two edits ago.

### 4. Writes and failure

- **Atomic writes**: temp file then an atomic replace, so a crash mid-write leaves the old
  file intact.
- **Assert before you mutate**: exact-match counts, marker counts, structural invariants —
  checked *before* the write, so a failed assertion leaves the file untouched.
- **Fail loudly**, with a reason a human can act on. Never swallow an exception to keep going.
- **Refuse the dangerous case** rather than warn about it, when refusing costs nothing.

### 5. Prove the guards — and prove them in the right order

**A gate is worth exactly what its negative case can see.** For every refusal written, feed it
the input it should refuse and show the refusal in the handback. Then run the happy path once
more to show the guard did not break it. Where a test asserts the refusal, the same test
first shows the attempt succeeding without the guard, under the same set-up: a refusal
proves nothing if the attempt would have failed anyway.

**When fixing a defect rather than writing a new guard, the order is the control.** Reproduce
the defect against the unfixed code and show it happening, *then* fix, *then* show it refused.

Verify only after the fix and a green result cannot distinguish **the guard works** from **the
defect was never there**. You have proven that the code does not currently do the thing you
already stopped it doing, which is a different claim. A fix reported with no red step behind
it reads identically whether or not the hole ever existed — and the case where it did not is
worse than it sounds, because now there is a guard nobody understands protecting against
nothing, and a handback that says the problem is solved.

If reproducing it is genuinely impractical — it needs production data, a third party, or a
race that cannot be forced — **say so, and say what was checked instead.** *"Could not
reproduce; the guard refuses the input the advisory describes"* is an honest report. Silence
about the missing red step is not.

**A change's own tests get the same treatment.** Show that they can fail: revert or break the
change, name the checks that fail, then restore the file and compare it byte for byte, or run
the control in a scratch copy. A control with nothing failing has found a hole in the tests.
Every wait in a test is bounded, so a control fails rather than hangs.

**A new test that waits on anything is run once on a deliberately busy machine before it is
trusted.** A quiet machine hides every dependence on timing. The agent starts the load
itself and stops it by handle, and the handback gives the counts quiet and loaded.

**A shared set-up that fails, fails once and keeps its cause.** Every test that needs it then
fails at once with that cause, and none rebuilds it. A set-up rebuilt by each test turns one
failure into many slow ones, none of them naming the cause.

**A stand-in for a program another tool runs does toward that tool what the real program
does:** it reads what it is handed, writes what is expected, and exits as the real one
would. A stand-in that does less passes while the input is small and fails the caller when
it is not. To see whether a stand-in is exposed, hand it a large input.

**Scope, so this stays a control and not ceremony.** It applies when the claim is *a defect is
fixed* or *a guard works* — security, correctness, anything where a passing result is the
evidence. It does not apply to documentation, copy, formatting, renames, or any change with
no refusal behavior to demonstrate. Those have nothing to go red, and inventing a step for
them buys nothing. This is the same gate-by-risk principle the box format already uses.

**The same rule governs the comment left behind in the code.** A comment asserting a
verification is itself a claim, usually written by whoever did the fixing about their own
work, so it carries **who established it and how**. A comment is evidence of what someone
believed, never evidence of what is true.

### 6. Before packaging

- Run the greps from section 2 and the tests from sections 1 and 5 **on the final tree, not on
  the draft**. Edits made after the check are unchecked.
- **List every file** going out, so the human can see the shape of it without reading it.
- **Name any section that did not apply, and why.** A docs-only change ships no executable
  code, so sections 1, 4 and 5 have nothing to run — saying that is different from claiming
  clean on checks that never ran. Bare "clean" covers both, which is exactly what makes it
  useless.
- If a second reviewer is available — another chat, a linter, a scanner — say so and invite
  it.
- **History cleaned before a repository goes public is not published by a force-push.** The
  human deletes the repository and recreates it from the cleaned clone with one ordinary
  push. A force-push leaves the replaced commits served by their hash and printed in the
  Actions and activity records. Better still: keep names and secrets out before the first
  push.

---

## The checks a repository carries

The numbered sections above are run by the agent on every change. The checks below are different in
kind: gates, tests and habits that a repository which builds, serves or deploys something
sets up once, so that the check on each change has something to run. That is why they are
here and not in the skill. Take the ones that apply and say which do not.

- **Read the built bytes, not only the source.** A gate reads every file a build produces for
  the home folder's path, the package managers' home folders, the repository's absolute path,
  and the user name as a part of a path. It fails closed when there is no output or no file
  was read, and it prints the file and the kind of finding, never the match.
- **Compiled artifacts carry no trace of the machine.** Remap the build machine's paths to a
  fixed neutral name at compile time. Pin the compiler to an exact version. Test that two
  builds from two folders give the same bytes. A published digest names the environment that
  built it.
- **A tool's default is not a decision.** Any setting that decides what leaves the machine is
  written explicitly in configuration, with a test that fails if it is missing or changed. An
  update to a tool should not be able to change what is sent.
- **Supported is not the same as turned on.** Check a capability in three layers: present in
  the dependency tree, switched on in the build, and observed on the wire or on the deployed
  host. Only the third proves it.
- **Deploy output names no machine.** A deploy script's printed plan shows the repository's
  and the home folder's paths as placeholders.
- **Tests cannot reach the network.** Tests run where no host but the loopback address can be
  reached, and a test proves it. A gate that must fetch a third party's file is the stated
  exception, and it fetches the file once a run. An error status or an unreadable body is a
  skip the gate states in its output and the CI run shows as a warning, because a third
  party's outage says nothing about the change; the claim is then "skipped", never "passed".
  A file the caller names that cannot be read is an error.
- **Tests do not read the machine's own configuration.** A test that reads it passes or
  fails by what one machine happens to have set. A test of a tool that reads user-level or
  system settings gives the tool settings of the test's own, and shows the tool reading
  them.
- **Material that must never be committed is refused, not remembered.** Where a tool produces
  files that must stay out of the history, a guard run by the gate and as a pre-commit hook
  refuses them by name and by content.
- **At the keyboard.** When the human runs a step by hand, each credential is read hidden into
  a variable, its length printed against the expected one, and unset at the end. No step
  carries a placeholder to edit. A plan is read before an apply. Hidden reads sit in a block
  of their own that holds every read the step needs, so no prompt opens partway through a
  paste and takes the next command as its answer. A value a later command needs is picked
  from earlier output by the step itself, never retyped. A long step runs under the
  machine's keep-awake, so sleep does not cut it off partway.
- **A helper is named as a helper.** A function or alias a step defines is introduced as
  one: what it does, and that it lasts only in that window. It is never written as a system
  command, or the human looks for it in the next window and does not find it.
- **Rotating a credential one person holds.** In this order: make the new one, store it,
  prove it by use, prove its limits by a request that must be refused, revoke the old one,
  prove the old one is refused. Revoking first leaves nothing that works if the new one
  fails, and a limit nobody has seen refuse is a limit nobody has proven.
- **Keeping an agent in its lane.** For a single operator, the effort goes into plain
  instructions and an environment without credentials: the rules file says what may be read
  and touched, every task repeats the limits that matter, and every run reports what it read
  outside its lane and why. Planted decoys with an automatic stop suit a larger operation
  that cannot read every session; there, the stronger signal is a real credential's
  fingerprint appearing where it should not.

Each of these is a guard, so section 5 applies to it: a gate that reads the built bytes is
shown failing on a planted path before its clean result counts for anything.

---

## What this looks like in a handback

Bad, and the most common shape:

> Fixed the path handling. Added validation. Tests pass.

Good, taken from a real fix in the sibling repository
[skill-claude-relay](https://github.com/fightingforsidewalk/skill-claude-relay), which is
where `relay.py` and the panes directory live:

> **ship-check: clean.** Four files going out: `relay.py`, `templates/pane.md`, `README.md`,
> `.gitignore`.
>
> The traversal: reproduced first against the unfixed script — `--role ../../tmp/probe` wrote
> `/tmp/probe.md`, outside the panes directory, shown below. Fixed with an allow-list plus a
> realpath containment check. Re-ran the same three inputs (`../../tmp/probe`, `x/../../y`,
> `..`): each refused with `invalid role name`. Happy path re-run: `--role build` still
> writes `panes/build.md`.
>
> Sections 1 to 4 otherwise: no secrets, no names, no placeholders, `.gitignore` present,
> LICENSE present and intentional. Writes are temp-file-then-replace with a
> count assertion before each.
>
> Section 5 has nothing else to run — no other refusals in this change.

The second one is longer and it is the only one a human can act on. It says what was
demonstrated, in what order, and what was not checked.

---

## Where the skill lives

`skills/ship-check/SKILL.md`, beside `skills/coding-agent-discipline/`. It installs the same
way: copy the folder into `.claude/skills/` in the repo, or upload it under
*Settings → Capabilities → Skills*, or paste its checklist into `CLAUDE.md` under standing
behaviors. `ADOPT.md` installs it with the rest.

---

## The general forms

**A check you ran silently is indistinguishable from one you skipped.**

**A gate is worth exactly what its negative case can see.**

**Verification after the fact cannot tell you whether the fix mattered.** The red step is not
ceremony; it is the only thing that makes the green step mean anything.

**A comment is evidence of what someone believed, never evidence of what is true.**

**A bare "clean" covers both *I ran it all* and *most of it did not apply and I did not
mention that*.** Name what did not run.
