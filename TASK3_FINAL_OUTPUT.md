# Task 3 - Fix the Mistake

the bad commit was 04ffe75. it added a junk line to todo.txt that said "this line should not be here". the rest of the commit was fine (marking feature A as done) but that line needed to go.

ran git revert 04ffe75 --no-edit

that created a new commit that undoes the changes. the original bad commit is still in history, its just cancelled out now.

why revert and not reset - because reset rewrites history. if this branch was already pushed or someone else pulled it, reseting would break things for them. revert is the safe option because it adds a new commit on top and doesnt touch anything thats already there. rule of thumb is: reset for local stuff you havent pushed yet, revert for anything thats already public.

todo.txt is now clean, the mistake line is gone.
