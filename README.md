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

# Git Exercise Walkthrough

## Task 1 - Inspect the history

used git log --oneline --all --graph to get a overview then git show on anything suspicious. found three bad commits - one that mixes unrelated changes, one with a junk line added to todo.txt, and one that commited a live API key. full details in TASK1_FINDINGS.md.

## Task 2 - Split the mixed commit

the "quick fix" commit had 3 unrelated changes in it. used interactive rebase with GIT_SEQUENCE_EDITOR to mark it as edit, then ran git reset HEAD^ to unstage everything. from there i staged and commited each file seperately with a proper message each time, then did git rebase --continue to finish up.

## Task 3 - Fix the bad todo.txt

ran git revert on the bad commit. chose revert over reset because the commit was already in the shared history - reset would of rewritten history and caused problems for anyone who already pulled it. revert just adds a new commit that undoes the change, history stays intact.

## Task 4 - Merge conflict

ran git merge feature/login, got conflicts in notes.txt and README.md. both files had valid changes on both sides so i kept everything - just manually edited out the conflict markers and made sure nothing got lost. used merge here because both branches had real work on them and a merge commit makes it clear in the log where they came together.

## Task 5 - Leaked API key

replaced the hardcoded key in secrets.txt with a placeholder and added the file to .gitignore. in a real scenario the key needs to be rotated immediatly and then scrubbed from git history using git filter-repo, followed by a force push and everyone re-cloning. just removing it from the current file isnt enough on its own.

## Task 6 - Rebase feature/login onto main

ran git checkout feature/login then git rebase main. finished cleanly, the feature/login commits were dropped since they were already in main from the merge. chose rebase over merge here because we already have a merge commit from task 4 - adding another one just to sync the branch would be pointless noise. rebase keeps things linear.

## Task 7 - Recover lost commit

used git reflog to find the orphaned commit (104d95f) that was reset away. created a recovery branch pointing at it then cherry-picked it onto main. the commit had a file called helpers.txt in it. reflog is the go-to for this kind of situation - git keeps commits around for about 30 days before cleaning them up so theres usually time to recover.

## How to avoid this stuff on a team

one change per commit, use conventional commit messages so its obvious what each commit does, never put secrets in files that get commited (use env vars or a secrets manager), protect main from force pushes, keep feature branches short lived and rebase them onto main regularly so conflicts stay small. a pre-commit hook that scans for secrets is also worth setting up.
