# Task 6 - Rebase and Sync

feature/login was still based off the old quick fix commit while main had moved way ahead. ran:

git checkout feature/login
git rebase main

it completed with no conflicts. the two commits from feature/login got dropped automatically because their changes were already in main from the task 4 merge - git saw them as already applied and skipped them. both branches now point to the same commit.

why rebase and not merge - we already have a merge commit in the history from task 4 that shows where feature/login was integrated. doing another merge just to sync the branch would add a second pointless merge commit with no real meaning. rebase keeps the history linear and clean. the tradeoff is it rewrites hashes so anyone else with the branch would need to force-pull, but on a local feature branch thats totally normal and expected.
