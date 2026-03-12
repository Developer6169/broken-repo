# Task 5 - Leaked Secret

secrets.txt had a hardcoded API key in it (sk_live_...). replaced it with a placeholder and added secrets.txt to .gitignore so it wont get commited again by accident. then commited both changes.

thats the exercise part. but in a real scenario just removing it from the current file isnt enough because the key is still visible in the commit history.

what i'd actually do in production:

rotate the key first, before anything else. assume its already been seen by someone. dont wait.

check the access logs on that service to see if the key was used by anything unexpected.

use git filter-repo to scrub the key from the entire history, then force push and have everyone re-clone. its disruptive but you have to do it.

tell the team what happened and why they need to re-clone.

to prevent it happening again - add .env and secrets files to .gitignore globally, set up a pre-commit hook or use something like git-secrets or trufflehog to catch secrets before they get commited, and use environment variables instead of hardcoding keys in files.
