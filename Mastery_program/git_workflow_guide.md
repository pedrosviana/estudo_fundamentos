# Git and code hosting: the workflow and the commands that matter

## The mental model

Git works in four places:

1. **Working directory:** the files you're editing.
2. **Staging area:** the changes you've selected for the next commit (`git add`).
3. **Local repository:** your commit history, on your machine (`git commit`).
4. **Remote repository:** the copy on GitHub, GitLab or Bitbucket (`git push` and `git pull`).

Git itself is the tool on your machine. GitHub is a hosting service built around it, which adds collaboration features: pull requests, code review, issues, and CI/CD (GitHub Actions).

## The team workflow (feature branch + pull request)

This is the flow most teams use, and the one to practice for your automation project:

1. **Get the code:** `git clone <url>` (once), then keep it updated.
2. **Create a branch** for your task, so `main` stays stable.
3. **Work in small commits** with clear messages.
4. **Push the branch** to the remote.
5. **Open a pull request (PR)** on GitHub. This is where teammates review your code and where the CI pipeline runs your tests automatically.
6. **Address review comments** with more commits on the same branch.
7. **Merge** after approval and green checks.
8. **Update your local `main`** and delete the finished branch.

On someone else's repository you don't have write access to, you first **fork** it (a copy under your account), work there, and open the PR from your fork. This is how open-source contributions work, and it's a good way to build a public profile.

```bash
git clone https://github.com/you/qa-api-tests.git
cd qa-api-tests
git switch -c feature/add-login-tests      # create and move to a new branch
# ...edit files...
git add .
git commit -m "Add negative tests for login endpoint"
git push -u origin feature/add-login-tests # -u links the local branch to the remote one
# open the PR on GitHub, get it reviewed and merged, then:
git switch main
git pull
git branch -d feature/add-login-tests
```

## Commands beyond add, commit, push, pull

### Seeing what's going on

- `git status`: what changed, what's staged, which branch you're on. Use it constantly.
- `git diff`: exact line changes not yet staged. `git diff --staged` shows what's about to be committed.
- `git log --oneline --graph --all`: compact history with branches.
- `git show <commit>`: the details of one commit.
- `git blame <file>`: who last changed each line, and in which commit. Useful for understanding why something exists.

### Branches

- `git branch`: list branches. `git branch -d <name>` deletes a merged one.
- `git switch <branch>` (or the older `git checkout <branch>`): move between branches.
- `git switch -c <name>`: create and move to a new branch.
- `git merge <branch>`: bring another branch's commits into your current one.
- `git rebase main`: replay your branch's commits on top of the latest `main`, for a linear history. Don't rebase commits you've already shared with others, because it rewrites history.

### Syncing with the remote

- `git fetch`: download remote changes without touching your files. It's the safe way to look before you integrate.
- `git pull`: effectively `fetch` plus `merge`. (`git pull --rebase` does `fetch` plus `rebase`.)
- `git remote -v`: shows which remote URLs you're connected to.

### Saving work temporarily

- `git stash`: put uncommitted changes aside so you can switch branches with a clean state. `git stash pop` brings them back.

### Undoing things (know which one fits the situation)

- `git restore <file>`: discard unstaged changes in a file. This is destructive, because those changes are gone.
- `git restore --staged <file>`: unstage a file, keeping your edits.
- `git commit --amend`: fix the last commit's message or add a forgotten file (only before pushing).
- `git revert <commit>`: create a new commit that undoes an old one. This is the safe way to undo something already pushed.
- `git reset --soft HEAD~1`: undo the last commit but keep the changes staged. `--hard` throws the changes away completely, so use it carefully.
- `git reflog`: a log of where your HEAD has been. It's your safety net when you think you've lost commits.

### Other useful ones

- `git cherry-pick <commit>`: copy one specific commit onto your current branch.
- `git tag v1.0`: mark a point in history, such as a release.
- `git bisect`: binary-search the history to find the commit that introduced a bug. It's particularly relevant for testers, because it answers "when did this start failing?".

## Merge conflicts

A conflict happens when two branches changed the same lines. Git stops and marks the file:

```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature/other-branch
```

To resolve it, edit the file to keep what's correct, remove the markers, then `git add` the file and finish with `git commit` (or `git rebase --continue` if you were rebasing). Conflicts are normal, so don't panic. Small branches that live a short time and get updated from `main` often produce far fewer of them.

## Good habits, with a QA angle

- **Use a `.gitignore`** so you don't commit things like `node_modules/`, `venv/`, `__pycache__/`, test reports, screenshots and `.env` files.
- **Never commit secrets** (API keys, passwords, tokens). Once pushed, they should be considered leaked even if you delete them later. Use environment variables or GitHub Secrets for CI.
- **Write meaningful commit messages:** "Add boundary tests for age validation" is better than "fix" or "changes".
- **Keep commits small and focused,** one logical change each.
- **Don't work directly on `main`.** Use a branch even in your personal projects, so the habit is natural when you join a team.
- **Run `git status` and `git diff` before each commit** to check you're committing only what you intend.
- **Protect `main` on GitHub** (branch protection rules) so merges require a PR and passing tests. Setting this up on your own repo is good practice and shows up well in a portfolio.

## Practice plan

Fit this into your Saturday blocks:

1. Create a repo and make three commits on `main`. Read the history with `git log --oneline`.
2. Create a branch, change a file, and merge it back through a pull request on GitHub.
3. Create a conflict on purpose (change the same line on two branches) and resolve it.
4. Break something, then recover it with `restore`, `revert` and `reflog`.
5. Add a GitHub Actions workflow that runs your tests on every pull request.

Once you can do step 5 comfortably, your API automation project is already working with a real professional workflow.
