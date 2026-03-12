# Task 7 - Recover Lost Commit

someone ran git reset HEAD~1 on feature/login which moved the branch pointer back one commit. the commit (104d95f "feat: Add helper documentation") wasnt deleted, just orphaned - nothing was pointing to it anymore.

ran git reflog and scrolled through until i found:

075274b HEAD@{82}: reset: moving to HEAD~1
104d95f HEAD@{83}: commit: feat: Add helper documentation

there it was at HEAD@{83}. created a recovery branch pointing at it to preserve it, then cherry-picked it onto main:

git checkout -b recovery/lost-commit 104d95f
git checkout main
git cherry-pick 104d95f

applied cleanly. the commit added a file called helpers.txt with some formatting and style guide notes.

git reflog is basically a safety net for this kind of thing. git keeps orphaned commits around for about 30 days before garbage collecting them so as long as you act fast you can almost always get lost work back. definitely one of the more useful commands to know about.
