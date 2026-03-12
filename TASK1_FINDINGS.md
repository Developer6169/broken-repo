# Task 1 - Findings

ran git log --oneline --all --graph and git show on each commit to figure out whats going on. found three problems:

commit 2ee27fa "quick fix" - this one bundles 3 unrelated changes into one commit. it touched README.md, config.txt and notes.txt all at once with just "quick fix" as the message. should of been 3 seperate commits.

commit 4a0530f - added a line to todo.txt that literally says "this line should not be here - it was added by mistake". pretty obvious one.

commit f6cd227 - created secrets.txt and hardcoded an API key in it (sk_live_...). this is the worst one. even if you remove the file the key is still sitting in git history.

also noticed feature/login diverged from main after the quick fix commit and both branches touched notes.txt differently so theres going to be a conflict when merging.
