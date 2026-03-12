# Project Documentation

This is a simple project with documentation files.

## Files

- notes.txt - Project notes
- todo.txt - Task list

## Features

- Feature A: Completed
- Feature B: In progress

## Recent Updates

- Performance improvements planned
- Database optimization completed

---

# Git Debugging Exercise — What I Did

This section explains how I approached each task, what commands I used, and the reasoning behind my decisions. Written as a walkthrough rather then a formal report.

---

## Task 1 — Inspecting the History

First thing I did was just get a feel for the repo:

```bash
git log --oneline --all --graph
git log --stat
git show <hash>
```

The graph view made it pretty obvious there were two branches (`main` and `feature/login`) that had diverged. Going through the commits one by one I spotted three problems:

- `2ee27fa` — labeled "quick fix" but touched README, config, and notes all at once. Clearly a rushed commit with no thought put into seperation of concerns
- `4a0530f` — added a line to `todo.txt` that literally said "this line should not be here". Hard to miss
- `f6cd227` — created `secrets.txt` and put a live API key in it (`sk_live_...`). This is the most serious one

Findings are in `TASK1_FINDINGS.md` if you want the full breakdown.

---

## Task 2 — Splitting the Mixed Commit

The "quick fix" commit had 3 completly unrelated changes bundled together. To split it I used interactive rebase:

```bash
GIT_SEQUENCE_EDITOR="sed -i 's/pick 2ee27fa/edit 2ee27fa/'" git rebase -i 12516f6
```

When git paused at that commit I ran:

```bash
git reset HEAD^
```

That unstaged everything from the commit but kept the changes in the working tree. Then I commited each file seperately:

```bash
git add README.md
git commit -m "docs: Add features section to README"

git add config.txt
git commit -m "feat: Add project configuration file"

git add notes.txt
git commit -m "chore: Update project status in notes"

git rebase --continue
```

The rebase finished cleanly and the "quick fix" commit was replaced by 3 proper commits with clear messages. This is the kind of thing that makes code review actually usable — you can review each change on its own merits instead of trying to untangle everything at once.

---

## Task 3 — Fixing the Mistake Safely

The bad commit (`04ffe75` after rebase) added a garbage line to `todo.txt`. The fix was straightforward:

```bash
git revert 04ffe75 --no-edit
```

**Why revert and not reset?**

Reset would of deleted the commit from history, which sounds appealing but its the wrong move if the commit is already on a shared branch. Anyone else who pulled that commit would have a different history than you, and force-pushing to fix it creates a mess for the whole team.

Revert is the safe option — it adds a new commit that undoes the changes, history stays intact, and nobody's work gets disrupted. Its also completly transparent about what happened and why.

---

## Task 4 — Resolving the Merge Conflict

Merged `feature/login` into `main`:

```bash
git merge feature/login
```

Got two conflicts — `notes.txt` and `README.md`. Both branches had legitimately edited these files after they diverged, so the resolution wasnt about picking one side over the other, it was about keeping both.

For `notes.txt` I kept all the notes from both branches (performance/database stuff from main + authentication stuff from feature/login). For `README.md` the feature/login branch just hadnt added anything to the recent updates section so I kept mains version.

```bash
git add notes.txt README.md
git commit -m "merge: Resolve conflict between main and feature/login"
```

The key thing with merge conflicts is to actually read both sides before deciding what to keep. Blindly accepting "ours" or "theirs" is how you lose work.

---

## Task 5 — Removing the Leaked Secret

The file `secrets.txt` had a hardcoded API key: `sk_live_1234567890abcdefghijklmnopqrstuvwxyz`

For the exercise I replaced it with a placeholder and added the file to `.gitignore`:

```bash
# edited secrets.txt to replace the key with YOUR_API_KEY_HERE
git add secrets.txt .gitignore
git commit -m "fix: Remove hardcoded API key and add secrets.txt to .gitignore"
```

**What I'd actually do in production:**

1. Rotate the key immediatly — assume its already been compromised
2. Check access logs on the service to see if anyone used it
3. Use `git filter-repo` to scrub it from the entire history
4. Force push all branches and have everyone re-clone
5. Add secret scanning to CI so this cant happen again (GitHub has this built in, also tools like `trufflehog` and `git-secrets`)

Just removing it from the current file isnt enough on its own — its still sitting in the commit history and anyone who clones the repo can still see it.

---

## Task 6 — Rebase and Sync

`feature/login` was still based on the old `2ee27fa` commit while main had moved well ahead. Synced it up:

```bash
git checkout feature/login
git rebase main
```

Completed with no conflicts. The two commits from feature/login were actually dropped during the rebase because their changes were already present in main from the Task 4 merge — git recognized them as already applied. Both branches ended up pointing at the same commit.

**Why rebase over merge here?**

We already have a merge commit in the history (from Task 4) that shows exactly where feature/login was integrated. Merging again just to sync the branch would add a pointless second merge commit with no real meaning.

Rebase keeps the history linear and clean. The tradeoff is that it rewrites commit hashes, so if anyone else has the branch checked out they'd need to force-pull — but in a solo or small team context with a feature branch thats not a big deal and is generally accepted practice.

---

## Task 7 — Recovering the Lost Commit (Bonus)

Someone had run `git reset HEAD~1` on `feature/login` which moved the branch pointer back one commit, making `104d95f` unreachable. The commit wasnt deleted, just orphaned.

Found it using reflog:

```bash
git reflog
```

Scrolling through the output I found:

```
075274b HEAD@{82}: reset: moving to HEAD~1
104d95f HEAD@{83}: commit: feat: Add helper documentation
```

There it was. Created a recovery branch to preserve it, then cherry-picked it onto main:

```bash
git checkout -b recovery/lost-commit 104d95f
git checkout main
git cherry-pick 104d95f
```

The commit contained a new file `helpers.txt` with some formatting and style guide notes.

`git reflog` is probably the most underrated git command. As long as git hasnt garbage collected the orphaned commits (takes about 30 days by default), you can almost always recover "lost" work. Knowing this exists has saved me a few times when a reset or rebase went wrong.

---

## How to Avoid These Issues on a Team

Honestly most of these problems come down to habits and tooling:

**Commit discipline**
- One logical change per commit — if you're writing "and" in your commit message you probably should of split it
- Use conventional commits (`feat:`, `fix:`, `docs:` etc.) — it forces you to think about what the commit actually is
- Review your own diff before commiting (`git diff --staged`) — takes 30 seconds and catches most mistakes

**Secrets**
- Never commit secrets, ever. Use environment variables or a secrets manager
- Add `.env`, `secrets.txt`, `*.pem` etc to `.gitignore` globally right now if you havent already
- Set up pre-commit hooks or use something like `git-secrets` to scan for patterns before they go in

**Shared history**
- Revert, dont reset, on any branch that other people have pulled
- Force push should feel scary — if it doesnt, something is wrong
- Protect `main` on GitHub/GitLab (require PRs, disable force push)

**Conflict prevention**
- Short-lived feature branches reduce the chance of big gnarly conflicts
- Keep your branch rebased onto main regularly so conflicts stay small and manageable
- Communicate with the team when you're touching shared files

---

## Challenges

The trickiest part was Task 2 — splitting the commit. Interactive rebase isnt something you use every day and the `GIT_SEQUENCE_EDITOR` trick to automate the `edit` marking took a bit of thinking. Once you understand that `git reset HEAD^` during a rebase just unstages the changes without losing them, the rest follows naturally.

Task 7 was actually fun. Reflog is one of those things that feels like magic the first time you use it to recover something you thought was gone forever.
