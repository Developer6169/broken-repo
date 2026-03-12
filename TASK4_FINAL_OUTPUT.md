# Task 4 - Merge Conflict

ran git merge feature/login and got two conflicts, notes.txt and README.md.

for notes.txt - both branches added different stuff after they split. main added performance and database notes, feature/login added authentication notes. both are valid so i kept everything, just put one block after the other.

for README.md - only main had new content in the recent updates section. feature/login didnt touch it so i just kept mains version.

staged both files and commited the resolution.

why merge and not rebase - both branches had real work on them and a merge commit makes it clear in the history where the two lines of development came together. rebase wouldve made it look like the feature/login commits were always on main which felt a bit misleading here.

all the content from both branches is preserved, nothing got lost.
