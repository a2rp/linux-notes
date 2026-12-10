# Chapter 043: Git Basics for Linux Command-Line Workflows

## Goals

Learn how Git tracks project history, inspect a repository, stage and commit changes, connect a remote, and avoid committing secrets.

## 1. Git vocabulary

- A repository stores project files and their history.
- The working tree is the current checked-out files.
- The index or staging area selects changes for the next commit.
- A commit is a recorded snapshot with a message and parent history.
- A branch is a movable name pointing to a line of development.
- A remote is a named reference to another repository, often hosted online.

Git works locally; pushing sends commits to a remote.

## 2. Inspect Git state

Inside a project repository:

~~~bash
git status
git branch --show-current
git log --oneline -5
git remote -v
~~~

These commands inspect state. Git status is especially useful before and after changes.

## 3. Stage and commit

A typical workflow:

~~~bash
git add README.md
git status
git commit -m 'Document project setup'
~~~

Review the staged changes before committing:

~~~bash
git diff
git diff --staged
~~~

git diff shows unstaged changes; --staged shows what is staged for commit. A commit message should describe the change.

Do not stage every file blindly if the project may contain secrets, generated output, or unrelated changes.

## 4. Remotes and push

Inspect remote URLs with git remote -v. Push the current branch only after reviewing commits and confirming the destination:

~~~bash
git push origin main
~~~

Branch names and authentication setup vary. Never include a token directly in a remote URL or command history. Use a credential manager or approved SSH configuration.

## 5. Ignore files and secrets

A .gitignore file tells Git to ignore matching untracked files. It does not remove a file already committed. Never commit private keys, access tokens, passwords, or sensitive data.

If a secret was pushed, revoke or rotate it immediately. Removing it in a later commit does not erase it from repository history or clones.

## 6. Exercises

1. What does git add do?
2. What does git commit do?
3. Which command shows staged changes?
4. What does a remote represent?
5. Does .gitignore remove a file already committed?
6. What should you do if a secret is pushed?
7. Why inspect git status before committing?

### Answers

1. It stages selected changes for the next commit.
2. It records a snapshot in local repository history.
3. git diff --staged.
4. A named reference to another repository.
5. No. It affects matching untracked files; tracked files remain tracked.
6. Revoke or rotate it immediately, then follow incident response guidance.
7. To verify exactly which files and changes will be included.

## 7. Hands-on challenge

In a disposable local repository, create a README, inspect status, stage only the README, inspect the staged diff, and commit. Do not add credentials or personal data.

### Example solution

~~~bash
mkdir git-practice
cd git-practice
git init
printf '%s\n' '# Git Practice' > README.md
git status
git add README.md
git diff --staged
git commit -m 'Add practice README'
git log --oneline
~~~

Git may require a configured author name and email. Set a local practice identity only if you understand the configuration scope. Do not push this exercise unless intended.

## Key takeaways

- Git records project history locally; push sends commits to a remote.
- Stage intentionally and inspect the staged diff.
- Use meaningful messages and check branch and remote before pushing.
- Ignore rules do not erase already tracked files.
- Treat secrets in Git history as exposed and rotate them.

## Further reading

- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git documentation](https://git-scm.com/docs)
- [GitHub: About repositories](https://docs.github.com/en/repositories)
