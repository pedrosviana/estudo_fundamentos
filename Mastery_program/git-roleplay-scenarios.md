# Git Practice Scenario: Your First Week as a QA Engineer

You are the new QA automation engineer. Marina is your team lead.
Everything runs on your computer: a local folder plays the role of GitHub, so no account is needed.

**Before you start:** use a macOS/Linux terminal or Git Bash on Windows, with Git 2.28 or newer. Run the commands in order, in the same terminal. Start in a folder that has no `git-practice` directory yet.

## Setup (run once)

```bash
mkdir git-practice
cd git-practice
git init --bare -b main remote.git      # the fake GitHub

git clone remote.git marina             # Marina's copy
cd marina
git config user.name "Marina"
git config user.email "marina@example.com"
echo "test: valid login returns 200" > login_tests.txt
echo "timeout=30" > config.txt
git add .
git commit -m "Initial test project"
git push -u origin main
cd ..
```

## Mission 1: Get the code and create a branch

> Marina: "Welcome! We need negative tests for login. Don't work directly on main."

```bash
git clone remote.git qa-api-tests
cd qa-api-tests
git config user.name "You"
git config user.email "you@example.com"
git remote -v
git switch -c feature/add-login-tests
git branch                               # * marks your current branch
```

## Mission 2: Commit and push your first test

```bash
echo "test: wrong password returns 401" >> login_tests.txt
git status
git diff                                 # not staged yet
git add login_tests.txt
git diff --staged                        # about to be committed
git commit -m "Add wrong password test for login"
git push -u origin feature/add-login-tests
```

On GitHub you would now open a pull request.

## Mission 3: Address the review

> Marina: "Good start. Please also cover an empty password."

```bash
echo "test: empty password returns 400" >> login_tests.txt
git add .
git commit -m "Add empty password test for login"
git push
git log --oneline --graph --all
git show HEAD
git blame login_tests.txt
```

## Mission 4: Merge and clean up

> Marina: "Approved, checks are green. Merging!"

```bash
# Marina merges your PR (this replaces the GitHub "Merge" button)
cd ../marina
git fetch
git merge --no-ff origin/feature/add-login-tests -m "Merge PR 1: login tests"
git push
cd ../qa-api-tests

# You update and clean up
git switch main
git pull
git branch -d feature/add-login-tests
git push origin --delete feature/add-login-tests
```

## Mission 5: Resolve a conflict

You and Marina change the same line.

```bash
git switch -c feature/longer-timeout
echo "timeout=60" > config.txt
git commit -am "Increase timeout to 60"

# Meanwhile, Marina pushes her own change
cd ../marina
echo "timeout=45" > config.txt
git commit -am "Increase timeout to 45"
git push
cd ../qa-api-tests

git fetch
git rebase origin/main                   # CONFLICT: this is expected
git status
cat config.txt                           # look at the conflict markers
```

> Marina: "Use 60, the staging server is slow."

```bash
echo "timeout=60" > config.txt           # resolve the conflict
git add config.txt
git rebase --continue                    # if an editor opens, save and close it
git push -u origin feature/longer-timeout

# Marina merges, then you clean up
cd ../marina
git fetch
git merge --no-ff origin/feature/longer-timeout -m "Merge PR 2: timeout"
git push
cd ../qa-api-tests
git switch main
git pull
git branch -d feature/longer-timeout
git push origin --delete feature/longer-timeout
```

## Mission 6: Interrupted by an urgent bug

> Marina: "Drop everything, we need a test for locked accounts!"

```bash
git switch -c feature/logout-tests
echo "test: logout returns 204" >> login_tests.txt   # unfinished work
git stash                                # put it aside

git switch -c hotfix/locked-account main
echo "test: locked account returns 403" >> login_tests.txt
git commit -am "Add locked acount test"             # typo on purpose
git commit --amend -m "Add locked account test"     # fix it before pushing

git switch feature/logout-tests
git stash pop                            # your work is back
```

## Mission 7: Undo mistakes

```bash
# Unstage, then discard an edit
git add login_tests.txt
git restore --staged login_tests.txt     # unstaged, edit kept
git restore login_tests.txt              # edit permanently discarded

# Copy the hotfix commit onto this branch
git cherry-pick hotfix/locked-account

# Undo safely with a new commit
git revert --no-edit HEAD

# Undo the last commit but keep the changes staged
git reset --soft HEAD~1
git status
git commit -m "Revert locked account test"

# "Lose" a commit, then recover it
git reset --hard HEAD~1
git reflog                               # your safety net
git reset --hard "HEAD@{1}"
git log --oneline -3
```

## Mission 8: Find when a test started failing

```bash
git switch main
echo "login=ok" > status.txt
git add status.txt
git commit -m "Add login status"
git tag v1.0                             # last known good release

echo "docs" > readme.txt
git add readme.txt
git commit -m "Add readme"

echo "login=broken" > status.txt
git commit -am "Refactor login"          # the bug

echo "more docs" >> readme.txt
git commit -am "Update readme"

git bisect start
git bisect bad                           # current commit fails
git bisect good v1.0                     # this one passed
git bisect run grep -q "login=ok" status.txt   # names "Refactor login"
git bisect reset
```

## Final checklist

- [ ] I created a branch and kept my work off `main`
- [ ] I pushed commits and updated my local `main`
- [ ] I resolved a conflict
- [ ] I used stash, amend, restore, revert, reset and reflog
- [ ] I found a bug with bisect

**Start over:** go to the folder that contains `git-practice` and delete that directory.
