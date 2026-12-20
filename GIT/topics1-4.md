# Git Interview Notes (Topics 1-4)
> Level: 4 YOE interview depth | Uses VS Code GUI, so each topic maps GUI to command

---

## Topic 1: Mental model
- **Three areas:** working directory (files on disk) -> staging area/index (snapshot being prepared) -> repository `.git` (committed history)
- **Flow:** edit -> `git add` -> `git commit`
- **Commit** = snapshot of the whole project (not a diff) + parent pointer(s) + author + message + SHA-1 hash. Git computes diffs on the fly.
- **Branch** = movable pointer to a commit (a tiny file holding a hash), so branches are cheap. Not a copy of code.
- **HEAD** = pointer to the current branch (which points to a commit).
- **Detached HEAD** = HEAD points directly at a commit, e.g. after checking out a tag or old commit. New commits there aren't on any branch, so create a branch to keep them.

**Interview-ready:** Three areas: working directory, staging area (assemble the next commit, allows selective commits), repository (committed snapshots). A branch is a movable pointer; HEAD points to the current branch, or directly to a commit when detached.

**Mistakes:** "commit stores the diff" (it stores a snapshot); "branch is a copy of code" (it's a pointer).

---

## Topic 2: Everyday commands
| Command | Purpose | GUI |
|---|---|---|
| `git status` | Changed / staged / untracked | Source Control panel |
| `git add` | Stage changes | `+` button |
| `git commit -m` | Save staged snapshot | Message box + Commit |
| `git diff` | Working dir vs staging | Click file under Changes |
| `git diff --staged` | Staging vs last commit | Click file under Staged |
| `git log --oneline --graph` | History | Graph / Timeline |

- `git commit` records what is **staged at that moment**. Edits made after `git add` are not included; they appear as modified/unstaged afterwards.
- `git commit -a` stages **modified + deleted tracked files** only. New untracked files are NOT included.
- Empty `git diff` + modified file = changes are already staged. Use `git diff --staged`.
- **Stash:** `git stash` saves **tracked** changes (staged and unstaged). Untracked files are skipped unless `-u` (`-a` also includes ignored files). `pop` = apply + drop; `apply` = apply + keep. `pop` doesn't restore staged state unless `--index`.
- **.gitignore** only affects **untracked** files. Already tracked file: `git rm --cached <file>`, then commit.
- **Leaked secret:** (1) rotate/revoke the credential FIRST, (2) `git rm --cached` + `.gitignore` + commit, (3) optionally scrub history with `git filter-repo`/BFG + force push (team must re-clone). A new commit does not remove it from history.

**Interview-ready (stash):** `git stash` saves modifications to tracked files, staged and unstaged, and leaves untracked files in place. Use `-u` to include them.

**Mistakes:** "add saves your work"; "stash only saves unstaged changes"; stopping at "remove it and commit" for a leaked secret.

---

## Topic 3: Branching and merging
- `git switch -c name` (create+switch), `git switch name`, `git branch -d name`. `switch`/`restore` are the modern split of the overloaded `checkout`.
- **`git merge X` merges X INTO the CURRENT branch.** Source = branch being merged in; target = branch you're on.
- Typical flow: `switch main` -> `pull` -> `merge feature` -> resolve -> build/test -> `push` (usually via PR).
- **Fast-forward:** target hasn't diverged (it's an ancestor of source). Git only **moves the pointer**. No new commit, same hashes, linear history.
- **3-way merge:** both branches have new commits. Uses common ancestor + both tips, creates a **merge commit with 2 parents**.
- **`--no-ff`:** forces a merge commit even when FF is possible. Pro: records that the feature branch existed, whole feature revertable via `git revert -m 1 <merge-commit>`. Con: noisier, more branched history; pointless if the team squash-merges.
- **Conflicts** happen when both branches changed the same lines (or edit vs delete). Cannot be detected before merging. Preview with `git merge --no-commit --no-ff`.
- Markers: `<<<<<<< HEAD` (current branch, e.g. main) ... `=======` ... `>>>>>>> feature` (incoming). Resolve: edit to final content, **delete all 3 marker lines**, `git add <file>` (not `add .`), `git commit` or `git merge --continue`, then build + test.
- `git merge --abort` only works while the merge is in progress. After the merge commit exists: `revert -m 1` or `reset` (Topic 5).
- `branch -d` refuses if tip commits aren't reachable from the current branch (merge not done, wrong branch, or **squash-merged**, since hashes differ). `-D` forces the delete of the pointer; commits are recoverable via `reflog` until GC. Verify the work is in main before using `-D`.

**Interview-ready (FF vs 3-way):** Fast-forward: target hasn't diverged, pointer just moves, no merge commit. 3-way: both have new commits, Git uses common ancestor + both tips and creates a merge commit with two parents.

**Interview-ready (conflict):** Git marks conflicts; I edit to the intended content, remove markers, stage, complete the merge, then run build/tests. `--abort` to bail out.

**Mistakes:** merging while on the wrong branch; blindly accepting Current/Incoming; "merge commit only on conflicts"; "fast-forward creates a commit"; reaching for `-D` without checking why `-d` refused.

---

## Topic 4: Merge vs rebase, interactive rebase
- **Merge:** merge commit, history preserved as it happened, branchy graph, existing hashes unchanged.
- **Rebase:** replays your commits on top of the target tip. Creates **new commits with new hashes** (rewrites history). Result: linear history.
- **Golden rule:** never rebase commits others have pulled (shared branches like main/develop). Rebase your own local/unpushed branches.
- Rebasing a pushed branch needs a force push: use **`--force-with-lease`** (fails if someone else pushed), not plain `--force`.
- Rebase conflicts occur per replayed commit: resolve -> `git add` -> `git rebase --continue`; bail with `git rebase --abort`. In a rebase, ours/theirs look swapped (HEAD = branch being rebased onto).
- **Interactive rebase** `git rebase -i HEAD~N`: `pick`, `reword`, `squash` (combine, keep messages), `fixup` (combine, drop message), `drop`, reorder lines. Used to clean up wip/typo commits before a PR. Terminal only; VS Code has no real UI for it.

| | Merge | Rebase |
|---|---|---|
| History | Preserved, branchy | Rewritten, linear |
| Hashes | Unchanged | New |
| Shared branches | Safe | Unsafe |
| Traceability | Shows integration point | Hides branch existence |

**Interview-ready:** Both integrate changes. Merge preserves history with a merge commit; rebase replays my commits onto the target, giving linear history but new hashes. Rebase on my own local branches to stay current and tidy commits; merge for shared branches. Never rebase commits others have pulled.

**Mistakes:** "rebase moves commits" (creates new ones); `--force` instead of `--force-with-lease`; rebasing a shared branch; saying one is simply "better" without the trade-off.

---

## Weak spots to revisit
- Stash: tracked vs untracked is the dividing line (not staged vs unstaged)
- Leaked secret: rotate first, history still contains it
- `git merge X` merges X into the CURRENT branch; source vs target terminology
- Fast-forward = pointer move, no commit
- `branch -d` fails on squash-merged branches
- Topic 4 not yet quizzed