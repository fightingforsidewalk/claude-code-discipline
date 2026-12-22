# Adopting this in a repo

Paste the prompt below into a **Claude Code session opened in the target repo** — that is the
seat that can read the stack and write `CLAUDE.md`. If the repo already has a `CLAUDE.md`, the
prompt adds to it; nothing is removed. The planning-chat side (`skills/coding-agent-discipline/`)
installs like any skill: copy the folder into `.claude/skills/` or upload it under
*Settings → Capabilities → Skills*; or paste `SKILL.md` into the planning chat's project
instructions. The agent's pre-ship check (`skills/ship-check/`) installs the same way on the
agent's side, and the prompt below copies it into the repo.

## The prompt

```
You are adopting a standing set of behaviours for this repository: rules for every coding
session, and a fixed HANDBACK block that ends every session that changes anything.
Nothing in it is specific to the project it came from except the placeholders in angle
brackets, which you will fill from THIS repo.
The template is the file CLAUDE.md.template in the package I have given you (or pasted below
this prompt). Do the following in order.

1. READ THIS REPO FIRST. Identify: the build command(s); the test command(s) and the current
   passing count; the checks exactly as CI runs them; whether a linter is actually configured
   (config file AND dependency AND script — if any is missing, there is no linter and no
   criterion may ever name one); the deploy targets and what a push to the main branch sets
   in motion for each; the database and how migrations are generated and applied; any files
   that count as "core" (an engine, a schema, a payments path) where a change deserves to be
   called out separately; what here should stop for review before it is committed
   (authentication, keys and secrets, deploy and release scripts, CI workflows, migrations,
   anything that changes what a deploy uploads); how dependency updates arrive, by hand or
   from an automated updater, and that updater's configuration; whether commits here are
   signed (read the configuration; never create, change or disable it); and any sibling
   repos on this machine that must be named as off-limits. Read no credential, and list
   nothing else on the machine.

2. INSTALL THE SHIP CHECK. Copy skills/ship-check/ from the package into .claude/skills/ in
   this repo, so it loads in every session here. If this repo already has a ship-check skill,
   show me the diff between the two and wait; do not overwrite it.

3. IGNORE THE LOCAL SETTINGS FILE. Add .claude/settings.local.json to this repo's .gitignore
   (create .gitignore if absent) unless a line there already covers it. It is one person's
   local settings and does not belong in the history. If the file is already tracked, do not
   remove it: say so under NEEDS YOU.

4. WRITE CLAUDE.md at the repo root from CLAUDE.md.template (create it if absent; if it
   exists, add the sections it lacks and merge the ones it has, removing nothing). Replace
   every <placeholder> with what you found in step 1. Where a placeholder does not apply,
   delete the line rather than leave it vague — a rule that names a check that does not
   exist is worse than no rule. Keep the Standing behaviors and Handback contract sections
   verbatim except for the placeholders.

5. SHOW ME THE DIFF to CLAUDE.md and .gitignore before committing anything. List every
   placeholder you filled and what you filled it with, and every line you deleted as
   not-applicable. If commits here are not signed, say so and ask whether the signing rule
   goes in: setting up signing is mine to do, never yours. If an automated updater merges
   on its own or has no waiting period, say so; do not edit its configuration. Wait for my
   approval. Do not commit, push, or run anything else before I approve.

6. AFTER I APPROVE: commit it (one commit, message in this repo's existing style — read the
   last ten commit messages first; signed where this repo signs; never a force-push), push,
   verify the hash on the remote — and end this session with a handback in exactly the shape
   the new CLAUDE.md specifies, describing this change. That handback is the proof the
   contract is installed; if it is missing a line, the installation is not done.

7. END WITH "NEEDS YOU": a numbered list of anything still on me. If nothing, "Needs you: nothing."
```

## Repository settings

The template's signing rule makes commits verifiable. A branch rule makes the main branch
refuse anything else. The rule is set in the repository's settings by the human, never by the
agent. On GitHub it is a ruleset:

- **On the default branch:** require signed commits, block force pushes, block deletion.
- **On release tags (`v*`):** block deletion and moving ("Restrict deletions" and "Restrict
  updates"). Creating new tags stays allowed.
- **No one exempt, the owner included.** The bypass list stays empty.

Prove it before trusting it. Under a temporary rule of the same kind on a throwaway branch,
push a signed commit and see it accepted, then push an unsigned one and see it refused. Then
remove both the rule and the branch.

The limits, stated plainly:

- The platform accepts any signature it can verify, including its own on edits made in its
  web editor. The rule stops unsigned pushes, not a key you do not trust.
- On some plans the rule is not enforced on private repositories.
- A repository where an automation pushes its own unsigned commits cannot require signatures.

Once release tags cannot be moved, a mistaken tag means a new version, never a moved one.

### Releases

- **Release immutability is on from day one**, on private repositories too, where it may be
  the only protection for a tag that the plan gives.
- **A release with files is drafted, filled, read back, then published.** Once published,
  its files and its tag cannot be changed.
- **A wrong release takes the next version**, never a reused number.
- **An immutable release can be deleted, but its tag name is spent for good.** A history
  scrub over released commits therefore releases again under new numbers.

### The outside check

A check that runs from the repository cannot guard itself: whoever can change the code can
change the check. So before any deploy or release script runs, the human verifies, on their
own machine and from their own list of keys kept outside the repository, the tag's
signature and that every commit since the last deployed tag is signed by a trusted key:

```
git fetch --tags
git -c gpg.ssh.allowedSignersFile=<your own list> tag -v <new-tag>
git -c gpg.ssh.allowedSignersFile=<your own list> log --format='%G? %h %s' <last-deployed-tag>..<new-tag>
```

The tag must verify, and every line of the log must begin with `G`. Anything else, or an
empty log where commits were expected, and nothing is deployed: it fails closed, because
the point is to refuse what cannot be checked. Pair it with
[`examples/signers.yml`](examples/signers.yml), under the optional higher tier below: the
workflow marks a push red within minutes, and this check is the one that an edit to the
repository cannot switch off.

## Dependency updates

The template's dependency rule has two halves: a new release waits seven days, and no machine
merges an update. Where an automated updater opens the pull requests, set the wait in the
updater's own configuration, so the pull request does not exist until the release is old
enough. With Dependabot that is the `cooldown` option:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"    # this repository's ecosystem
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
```

The cooldown holds back version updates only. Security updates, which are the fixes for
published advisories, are not held back, and that is the first exception the rule makes. The
second is your own release: the wait may be skipped only for a release by the repository's
own owner whose tag verifies as signed by the owner's own key. The wait guards against a
stranger's release, and that one is not a stranger's. Anyone else's release keeps the
seven days, signed or not. Leave automatic merging off: the pull request is read and applied
by a task, in a box, like any other change. A compiler or toolchain pinned where the updater
does not look is held to the same seven days, counted by hand from its release date.

### The optional higher tier

For a repository that holds keys, issues signed records, or ships something other people rely
on for their own security, there are two more steps: read the source diff of every dependency
update before merging, and diff the bill of materials on every change. It is optional because
it is real effort on every update. Take it where it applies, and delete its line from
`CLAUDE.md` everywhere else.

The same tier has a third step: check the signer, not just the signature. A branch rule that
requires signatures is satisfied by any verified key. This check asks for a trusted one:

- A list of trusted public keys is kept in the repository.
- On every push, a check confirms that each commit from a dated starting point is signed by a
  key on that list as the list stood in the commit's parent, so no commit can vouch for
  itself by adding its own key. Release tags are checked the same way.
- The starting point is the first commit that added the list. Commits before it are not
  checked.
- It fails closed: a commit or tag it cannot check counts as a failure.
- The actions it uses are pinned to a full commit hash.

[`examples/signers.yml`](examples/signers.yml) is that check as a GitHub Actions workflow.
Copy it to `.github/workflows/signers.yml` and keep the list in `.github/allowed_signers`,
one line per key, with both placeholders replaced by your own:

```
<signer-email> namespaces="git" ssh-ed25519 <public-key>
```

Its limits:

- It marks a push red within minutes and cannot block it.
- It does not defend against someone who can also edit the check. That is what the account's
  own sign-in protection is for.

## Updating a repo that already adopted it

When this package changes, bring a repo's `CLAUDE.md` up to date with the box below, in a
Claude Code session opened in that repo. Adoption adds and removes nothing; an update has to
replace, because a reworded rule kept alongside its old wording is two rules. So the update
takes the template's current text for every standing behaviour and the handback contract,
keeps everything specific to the repo, and stops to show you the diff before committing.

`CLAUDE.md` carries no version line. Which package commit a repo matches is recorded in the
commit message that brought it in, where git keeps it honest, rather than in a marker in the
file that someone can bump without the change behind it. Record the release tag you follow
there as well as the commit.

Have the planning chat give the box the next number in the project's sequence; with no
planning chat, drop the number and run it without one.

```
=== BOX <number>: update CLAUDE.md to the current coding discipline ===
Repo:       <absolute path of the repo>
            remote <name> · head origin/<main> after a pull · tree clean. Stop on a mismatch.
Key:        no key, discipline update
Goal:       This repo's CLAUDE.md carries the package's current standing behaviours and
            handback contract, with every repo-specific rule kept.
Hazards:    Exposure and security: CLAUDE.md and the commit message are read by everyone
             who can read this repo. Nothing from the package's clone path, this machine or
             any other project goes into either.
            Stop gates: the STOP after step 5; a commit that is unsigned where this repo
             signs, signed by any key but the one the Signing key line names, or whose
             author is not the no-reply address, stops before the push.
Reads first: none — the design relies on no platform behaviour
Keyboard first: none
Context:    The package is at <local clone path> (git pull there first). If it is not on
            this machine, read https://github.com/fightingforsidewalk/claude-code-discipline
            instead. You may read the package; never write to it. Read only the package and
            this repo.
Scope IN:   1. CLAUDE.md
            2. .claude/skills/ship-check/SKILL.md
            3. .gitignore, only to add .claude/settings.local.json where no line covers it
Scope OUT:  no other file; no --force
Tests:      none — a rules file has no test of its own. What stands in is the diff at the
            STOP, read by the human.
Steps:      1. confirm the Repo line; pull the package; note its commit hash
            2. find the last commit here whose message names a package commit, if any, and
               diff the package from that commit to now; otherwise compare against the
               whole template
            3. for each standing behaviour and the handback contract, take the template's
               current wording; keep every rule, line note and section specific to this
               repo; where this file has its own version of a rule the template changed,
               show both and recommend one
            4. recopy skills/ship-check/SKILL.md into .claude/skills/ship-check/
            5. add .claude/settings.local.json to .gitignore where no line covers it
            STOP: show the diff, what was replaced, what was kept as repo-specific, and
            any rule needing a choice. Wait for approval.
            6. commit the files by name with a message naming the package commit, e.g.
               "Coding sessions: update to claude-code-discipline <tag> (<hash>)"; push;
               verify the hash on the remote
Docs:       CLAUDE.md is the doc
Commit:     one coherent commit after the approval, pushed; a second only if CI forces a
            fix; never a force-push; no-reply author, and signed where this repo signs
Signing key: where this repo signs, signed means signed by its own key.
            `git log -1 --format='%G? %GK'` prints G and the fingerprint that
            `ssh-keygen -lf <this repo's public key file>` prints. Read only that public
            file. Any other key, or none, stops before the push.
Acceptance: - hash on the remote; git status --porcelain clean
            - the commit message names the package commit used
            - handback in the shape the updated CLAUDE.md specifies, Task line opening with
              this box's number
=== END BOX ===
```

## After it runs

From then on, every session in that repo reads the contract automatically. The first real
handback you get back is the test: if its Surprises section says "none" on a task that
plainly had edges, send it back and ask for them.
