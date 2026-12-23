# gh-draft publication locks

A PR that must not go public before a set date is prepared locally, signed and
frozen with `gh-draft freeze`. The freeze records checksums. The publication
lock described here also keeps the frozen work from being published by
accident before then, whether by you, a script or an agent. It is a guard
against mistakes, not a security boundary: anything running as your user can
get around it (see [Limitations](#limitations)).

There is no unlock command. Running `gh-draft publish` is the only way to release
a lock. It authorizes exactly one push and releases the lock only once the PR
exists, so there is no unlocked state that could be forgotten.

## Commands

```sh
# In the worktree of a clean, signed branch whose PR draft is ignored (.prs/):
gh-draft freeze .prs/<name>.md           # baseline + lock; prints the SHA-256 to keep elsewhere
gh-draft refreeze -n .prs/<name>.md      # after editing only the draft: what would change
gh-draft refreeze .prs/<name>.md         # accept the edited draft; the lock stays in place
gh-draft refreeze -n .prs/<name>.md      # after re-signing the commits: the pairs, and commands to compare them
gh-draft refreeze .prs/<name>.md         # accept the re-signed commits; a new lock replaces the old one
gh-draft verify .prs/<name>.md           # read-only: integrity, lock and hook status
gh-draft verify .prs/<name>.md --expect <SHA-256>
gh-draft locks                           # every lock, with its state and worktree
gh-draft publish -n .prs/<name>.md       # what would be published; changes nothing
gh-draft publish .prs/<name>.md          # the one deliberate way out
```

`verify` exits 0 only if the checkout matches the baseline and protection is
active: the lock is registered (or implied by a baseline) and the pre-push hook
that Git runs for this repository checks locks.

## What each piece does

**`gh-draft freeze`** writes the integrity baseline as before
(`~/.local/state/gh-draft/freezes/<sha256 of the draft path>.json`, replaced
only by `refreeze`). It also writes a lock, `~/.local/state/gh-draft/locks/<id>.json`,
identified by:

- the repository's root commits, which are the same in every clone, worktree and fork,
- the branch,
- the frozen commit.

The lock also lists the commits it protects: every commit of the frozen branch
that is not on a remote-tracking ref (`git rev-list <commit> --not --remotes`),
and the lowest of them. It refuses to start a second lock for a branch that is
already locked. Running `freeze` on a draft frozen before locks existed
registers its lock from the *existing* baseline, leaving the baseline as it is.
If the checkout has changed since, the lock is still registered (from the
baseline's commit), and the mismatch is reported and not accepted.

**`gh-draft refreeze`** accepts an edited draft into an active freeze
without releasing the lock. It requires a registered lock that is not yet
published and no publication in progress. It refuses unless the draft is the
only difference from the baseline: HEAD, the branch, tracked files and other
ignored or untracked files must all still match. It shows the old and new
draft SHA-256 and fingerprints, then asks on the terminal (`/dev/tty`) for the
first 12 characters of the new fingerprint. There is no `--yes`, and with no
terminal it refuses. `--expect` additionally pins the new fingerprint, and
`-n` stops before the prompt.

After a second check of the checkout it:

1. copies the old baseline and lock to
   `archive/<date>/<time>-freeze-<key>.json` and `…-lock-<id>.json`;
2. replaces the lock in place with one rename. The lock keeps its id, since
   the id depends only on the root commits, branch and commit. It gets the new
   fingerprint and draft SHA-256, and a `refrozen` entry naming both
   fingerprints and the archive copies;
3. appends a `refrozen` event to `publications/<id>.jsonl`;
4. replaces the baseline in place with one rename.

Neither file is ever missing, and the pre-push check reads only the lock's
branch and commits, which do not change, so pushes stay refused throughout.
Between steps 2 and 4, `verify` and `publish` fail because the baseline and
the lock disagree. Running `refreeze` again finishes the replacement without
archiving twice. Only one refreeze runs at a time.

**Re-signed commits.** `refreeze` also accepts a HEAD that re-signs the frozen
commits, for example after `git rebase --exec 'git commit --amend --no-edit -S'`
onto the same base. It pairs each unpublished commit of the branch with one of
the frozen commits, and each pair must be the same commit object once the
`gpgsig` header and the committer timestamp are left out: the same tree,
parents (or their re-signed counterparts), author, committer identity and
message. The number of unpublished commits must match, the trees of both tips
must be the same, and the new tip needs a good signature. The draft may change
at the same time. Anything else, such as a rebase onto a new base or an edited
commit, is refused; see the recovery steps below.

It lists the pairs, the old and new signature, and read-only commands to check
the re-sign yourself, run in the worktree:

```sh
git range-diff <old base>..<old> <new base>..<new>            # '=' per commit: the same patch
git diff <old> <new>                                          # no output: the same files
diff <(git cat-file commit <old>) <(git cat-file commit <new>) # only committer date and gpgsig
git log --show-signature -1 <new>
```

Each base is the parent of that side's lowest unpublished commit, so after a
rebase onto a new base the range-diff compares the branch's own patches. Every
refusal where HEAD moved prints the same commands, whatever else changed. After
the same confirmation as above, it:

1. copies the old baseline and lock to the archive;
2. writes a new lock, `locks/<new id>.json`, since the id names the commit. It
   protects the new commits and keeps the old lock's protected commits and
   anchors, so the unsigned copies stay locked too. It records `resigned_from`
   and a `resigned` entry with the commit pairs and the archive copies;
3. appends a `resigned` event to both locks' `publications/<id>.jsonl`;
4. replaces the baseline in place with one rename;
5. removes the old lock.

Between steps 2 and 5 two locks claim the baseline and `verify` and `publish`
fail, but the branch stays locked. Running `refreeze` again with the same
checkout and draft finishes the steps without asking again.

**The global pre-push hook** (`~/.config/git/hooks/pre-push`, from nix-home's
`dotfiles/git/hooks/pre-push`) runs `gh-draft lock-check` whenever the lock
store holds a record. The check reads the ref updates Git is about to make
from the hook's stdin and refuses an update when:

- its local or remote ref is `refs/heads/<locked branch>`, under any remote or name;
- the pushed object, with tags peeled, contains a protected commit, so
  descendants, raw SHAs, tags, `--all`, `--mirror` and `--tags` are covered;
- it is not a commit (a tree or blob) in a repository a lock applies to,
  because that cannot be checked.

A lock applies to a repository when its root commits or its protected commits
are present there, which includes every sibling worktree and other clones that
fetched the commits. Deletions pass. One refused update refuses the whole push.
Pushes in unrelated repositories and pushes of unrelated branches pass. After
the lock check the hook runs its other steps as before: the AI-trailer check,
then the repository's own `hooks/pre-push`, which still gets the same stdin.

It **fails closed**. An unreadable lock record, a record or directory with the
wrong permissions, malformed hook input, or gh-draft missing while locks exist
refuses *every* push, with a message naming the problem. The refusal messages
name only the ref and a short lock id. Details are in `gh-draft locks`.

**Plain `gh-draft <draft>`** (create or update) refuses a draft whose path or
content matches a lock, and any PR draft run from a locked branch. It does so
before it asks gh anything. Unfrozen drafts work exactly as before.

**`gh-draft publish`**:

1. verifies the freeze: baseline, lock, clean checkout, HEAD on the frozen
   commit, hook active, and a good signature on the frozen commit;
2. reads the remote branch and any PR for it (read-only);
3. shows the repository, push remote and URL, branch → ref, commit, signature,
   PR title, base, head and draft flag;
4. asks on the terminal (`/dev/tty`) for the first 12 characters of the
   commit. There is no `--yes`, piped input does not count, and with no
   terminal it refuses;
5. checks the freeze again, then writes a one-shot authorization
   (`authorizations/<id>.json`, valid 15 minutes). It covers this lock, this
   remote and URL, this commit, `refs/heads/<branch>`, and a new remote ref
   only. Its nonce goes to the hook in the environment of that one push and is
   never written to disk;
6. pushes `<commit>:refs/heads/<branch>` (no follow-tags, no submodules). The
   hook lets through only a push that is exactly that one update, uses the
   authorization up, and still refuses anything that touches *another* lock;
7. creates the PR with gh-draft's usual arguments plus `--head`, records it,
   releases the lock, and writes `pr:`/`filing: done` back into the draft as a
   normal create does.

Every step is appended to `publications/<id>.jsonl`, which is kept as the
audit record. The authorization is revoked on any exit. If the run is
interrupted or fails at any point, the lock stays in place. Rerunning `publish`
resumes: a branch already at the frozen commit is not pushed again, and an
existing PR for the branch is recorded instead of creating a second one. A
remote branch or PR at a *different* commit stops it.

## State

All private to the user (directories 0700, files 0600), outside every repository:

| path under `~/.local/state/gh-draft/` | written by | changed later |
|---|---|---|
| `freezes/<key>.json` | `freeze` | only by `refreeze`, replaced in place |
| `locks/<id>.json` | `freeze`, `refreeze` of re-signed commits | only by `refreeze`: replaced in place, or removed after a re-sign |
| `archive/<date>/*.json` | `refreeze` | never |
| `publications/<id>.jsonl` | `publish`, the hook | appended only |
| `authorizations/<id>.json` | `publish` | removed when used, revoked or expired |

## Installation

On threefour it is installed and active. The hook lives in nix-home
(`dotfiles/git/hooks/`, linked into `~/.config/git/hooks/` by
`home/common.nix`), and the machine-local `~/.gitconfig` sets
`core.hooksPath = ~/.config/git/hooks`. The hook looks for gh-draft at
`~/Git/xai/scripts/main/gh-draft`, then on `PATH`. On another host:
`./hm switch` in nix-home, check that `~/.gitconfig` sets that `hooksPath`, and
confirm with `gh-draft verify` in a frozen worktree ("Pre-push guard: active").

A repository with its own `core.hooksPath` (for example `.githooks`) does not
run the global hook. `verify` then reports the guard as NOT ACTIVE for it.

Tests: `tests/test-gh-draft-lock [HOOKS_DIR]` (default: the installed hooks). It
uses temporary repositories, linked worktrees, local bare remotes, SSH-signed
commits, a pseudo-terminal and a fake `gh`, with its own HOME and git config.
Nothing reaches GitHub. It takes about ten seconds.

## Recovery

- **Interrupted or failed publish:** run `gh-draft publish <draft>` again.
  `verify` says "Publication in progress" when the branch is pushed but no PR
  is recorded yet.
- **"Another publication of this lock is in progress":** a crashed run left an
  authorization. It expires 15 minutes after it was written.
- **Every push refused, "lock check failed":** the message names the file. Fix
  its permissions (`chmod 600` the file, `chmod 700` the directory), or move a
  damaged file out of `~/.local/state/gh-draft/`.
- **"gh-draft … was not found":** restore the scripts checkout, or put
  `gh-draft` on `PATH`.
- **Editing only the draft before publication:** `gh-draft refreeze
  <draft>`. An interrupted refreeze leaves `verify` failing; run it again.
- **Re-signing the frozen commits** (same content, new signatures):
  `gh-draft refreeze -n <draft>`, then `gh-draft refreeze <draft>`.
- **Reworking a frozen branch before publication** (amend, rebase onto a new
  base, new commits): `refreeze` refuses this, locks are not re-created, and `freeze` refuses a second lock for
  the branch. Releasing the old freeze is a deliberate manual step. `gh-draft
  locks` gives the lock id, and the lock file names its baseline. Move both
  files to an archive directory outside `~/.local/state/gh-draft/`, then
  freeze again. Move both: a baseline alone still counts as a lock.
- **Abandoning a freeze:** the same manual move, for both files.

## Limitations

The lock prevents accidents by people and tools that go through `git push` and
gh-draft. It cannot stop:

- `git push --no-verify`, or any client that skips hooks. That includes
  libgit2/JGit-based tools, and Git run with another hook path
  (`-c core.hooksPath=…`, `GIT_CONFIG_GLOBAL`, a repository's own
  `core.hooksPath`);
- writes that are not pushes: `gh api` or the REST/GraphQL API (blobs, trees,
  commits and refs can all be created that way), the web UI, or pasting the
  patch into an issue, PR or gist;
- copies with new commit IDs: cherry-picks, squashes, re-typed patches. The
  lock follows commits and the branch name, not content. gh-draft's own check
  matches the draft's exact content or path, not an edited copy;
- pushes from places without the hook or the lock store: another machine, or
  an Enclave container. Enclave mounts `~/.gitconfig` (so `core.hooksPath`
  points at a directory that does not exist there, and Git runs no hooks) but
  not the hook or `~/.local/state`;
- anything running as you: it can edit or move the state, set the hook path,
  or read the nonce from the environment of the publishing `git push`.

Also by design:

- Commits already on a remote-tracking ref at freeze time are not protected;
  only the branch name is, then. A frozen branch based on another unpublished
  branch protects those commits too.
- Pushing to a local path is refused like any other push.
- While any lock exists, every push runs a short Python check (about 0.1 s).

## Agent sessions

These are suggestions; none of them is configured by this change.

- Enclave Claude sessions already deny `git push` and the `gh` write commands
  (`dotfiles/enclave/patches/claude/settings.json` in nix-home). Host Claude
  Code (`~/.claude/settings.json`) denies nothing. The same `permissions.deny`
  list there would add a second layer before the hook. Add `Bash(gh api *)`,
  `Bash(gh-draft publish *)` and `Bash(git * --no-verify*)` to it.
- Give agents credentials that cannot publish: a read-only fine-grained
  `GH_TOKEN`, and no SSH agent socket holding a key with push access. This is
  the only one of these that also holds against `gh api` and `--no-verify`.
- Keep frozen worktrees out of agent sessions, or mount them read-only, so an
  agent never sits on a locked branch.
- `gh-draft publish` needs a terminal and a typed commit prefix. Agents usually
  run commands without a controlling terminal, so it refuses for them. Keep
  publication a step you run yourself.
