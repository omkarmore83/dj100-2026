# Contribute with Git in a terminal

Read the privacy and account-age guidance in [README.md](README.md) first.
Only change your own file. Be kind and keep contributions appropriate for class.

## Before class

You need Git, an eligible GitHub account, and working GitHub authentication.
Confirm Git is installed:

```sh
git --version
```

For HTTPS pushes, GitHub does not accept your account password. Use a configured
credential manager or another supported method from
[GitHub's authentication guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).
Never paste a token into a file, command shared with class, or pull request.

## 1. Fork and clone

On https://github.com/omkarmore83/dj100-2026, click **Fork > Create fork**.
Clone **your fork**, replacing `YOUR-GITHUB-USERNAME` below:

```sh
git clone https://github.com/YOUR-GITHUB-USERNAME/dj100-2026.git
cd dj100-2026
```

Cloning downloads the files and their Git history to your computer.

## 2. Protect your commit email

Commits can publish the author's name and email. In GitHub **Settings > Emails**,
enable email privacy and copy your GitHub-provided **noreply** email address.
Use that exact address; do not guess its format.

Run these commands inside your clone, replacing both placeholders:

```sh
git config user.name "YOUR-CLASSROOM-NICKNAME"
git config user.email "YOUR-GITHUB-NOREPLY-EMAIL"
```

These settings apply to this repository, not every repository on your computer.
Inspect them before committing:

```sh
git config user.name
git config user.email
```

Ask your teacher for help if you cannot confirm a private commit email.

## 3. Make a branch and file

```sh
git switch -c first-checkin
```

In your editor, copy `templates/check-in.md` to
`check-ins/YOUR-NICKNAME.md`. Replace the nickname in the filename and all
placeholders inside the file. Use lowercase letters, numbers, and hyphens in
the filename, for example `check-ins/pixel-panda-7.md`.

## 4. Inspect, stage, and commit

Replace `YOUR-NICKNAME` in the following commands:

```sh
git status
git add check-ins/YOUR-NICKNAME.md
git diff --cached
git commit -m "Add YOUR-NICKNAME check-in"
git log -1
```

`git status` shows what changed. `git add` stages the selected file for the next
commit. `git diff --cached` shows exactly what you are about to save. Stop if
you see personal information or another person's changes.

## 5. Push and open a pull request

```sh
git push -u origin first-checkin
```

A commit saves locally; a push uploads commits to GitHub. `origin` is your fork.

Open https://github.com/omkarmore83/dj100-2026/pulls and select
**New pull request > compare across forks**. Choose:

- **Base:** `omkarmore83/dj100-2026`, branch `main`.
- **Head:** your fork, branch `first-checkin`.

Review the diff and create the PR with the title `First check-in: YOUR-NICKNAME`.
Your teacher will review and merge it.

## Respond to feedback

Edit your file on the same branch, then repeat `git add`, `git diff --cached`,
and `git commit` with a message describing the correction. Run `git push`.
Your existing PR updates automatically; do not open another PR for that fix.

## Troubleshooting

- **Permission denied on push:** Check `git remote -v`. `origin` should point
  to your fork, not the class repo. Confirm authentication with your teacher.
- **`git switch` is unavailable:** Your Git version may be old. Ask your teacher
  to help update Git, or use `git checkout -b first-checkin`.
- **Nothing to commit:** Save your file in the editor and check `git status`.
- **Merge conflict or rejected push:** Ask your teacher. Do not force-push.

For the browser-only route, use [README.md](README.md).
