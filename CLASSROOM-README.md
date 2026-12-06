# Classroom walkthrough: your first GitHub check-in

**Goal:** Each student saves one Git commit and submits one GitHub pull request
(PR). Everyone uses the same GitHub repository, but works on their own branch.
No forks are needed. The instructor reviews and merges each PR into `main`.

## Prerequisites: what to install

Set up each computer before class. The command-line exercise needs **Git** to
save and upload changes, **GitHub CLI (`gh`)** to sign in and open a pull
request, and a **plain-text editor** to edit the check-in. [VS Code](https://code.visualstudio.com/download)
is optional; Notepad on Windows or TextEdit in plain-text mode on Mac also
works. Students also need a web browser, internet access, and an eligible
GitHub account.

### Windows

1. Install [Git for Windows](https://git-scm.com/install/windows). It includes
   **Git Bash**, the terminal you'll use for the exercise.
2. Install [GitHub CLI](https://cli.github.com/) using its Windows installer.
   If Windows Package Manager (`winget`) is available, you can install both
   tools from PowerShell instead:

   ```powershell
   winget install --id Git.Git --exact
   winget install --id GitHub.cli --exact
   ```

3. Open **Git Bash** from the Start menu after installing. Use it, not
   PowerShell, for the rest of this walkthrough so commands like `cp` and
   the multi-line pull request command work as written.

### macOS

1. Open **Terminal**. If `git --version` doesn't report a version, install
   Apple's Command Line Tools (which include Git). Run this command and
   follow the installation prompt; you don't need the full Xcode app:

   ```sh
   xcode-select --install
   ```

2. Install GitHub CLI. If [Homebrew](https://brew.sh/) is already set up, run:

   ```sh
   brew install gh
   ```

   Without Homebrew, use the universal macOS `.pkg` installer from the
   [GitHub CLI releases page](https://github.com/cli/cli/releases/latest).
   It works on both Apple silicon and Intel Macs.

### Verify on either platform

Open a fresh **Git Bash** window on Windows or **Terminal** window on Mac:

```sh
git --version
gh --version
```

Both commands should print a version number. If installation is blocked on a
school-managed computer, ask school IT before class or use the
[browser exercise](README.md#your-first-contribution-in-the-browser), which
requires no installs.

## Before class

Share [the class repository](https://github.com/omkarmore83/dj100-2026).
Before class, the instructor must [protect `main` and invite students as
collaborators](TEACHER-GUIDE.md#protect-main-and-invite-students). Students must
accept their own invitation before they can push a branch.

This is a **public** exercise. Use unique classroom nicknames and do not publish
real names, ages, schools, locations, photos, personal email addresses, or
credentials. GitHub usernames and activity are public; a nickname does not make
an account anonymous. Check account eligibility and any required approvals first.
Use the [offline exercise](TEACHER-GUIDE.md#offline-alternative-no-github-account)
for students who cannot participate publicly or are not eligible for GitHub.

## 1. Sign in and clone the class repository (10 minutes)

Run these commands in order. Stop and ask the instructor if a command fails.

```sh
gh auth login --hostname github.com --git-protocol https --web
gh auth status --hostname github.com
gh auth setup-git --hostname github.com
```

- `gh auth login` signs you into GitHub through your browser. If asked whether
  to authenticate Git with your GitHub credentials, choose **Yes**.
- `gh auth status` shows which GitHub account is active. Make sure it is the
  account that accepted the collaborator invitation.
- `gh auth setup-git` lets Git use that sign-in when uploading your commit.

In a terminal, start in a folder where you don't already have a `dj100-2026`
folder. Everyone runs the same commands:

```sh
git clone https://github.com/omkarmore83/dj100-2026.git
cd dj100-2026
git remote -v
```

- `git clone` downloads the class repository and its history to your computer.
  Your clone is local; it doesn't create a second repository on GitHub.
- `cd` moves the terminal into the downloaded folder.
- `git remote -v` lists the online repository Git will contact. `origin` should
  point to `omkarmore83/dj100-2026`.

## 2. Set your commit identity (5 minutes)

In GitHub, open [Settings > Emails](https://github.com/settings/emails),
enable **Keep my email addresses private**, and copy the `noreply` address
GitHub shows. Don't use your personal email or guess the address. Replace
`YOUR-GITHUB-NOREPLY-EMAIL` with that exact address. Replace `pixel-panda-7`
with your own unique nickname wherever it appears in the commands below.
Use only lowercase letters, numbers, and hyphens in the nickname.

```sh
git config --local user.name "pixel-panda-7"
git config --local user.email "YOUR-GITHUB-NOREPLY-EMAIL"
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

`git config --local` sets the name and email for this copy of the repository
only. The two `git var` commands show the identity Git will record for the
author and committer. Both should show your nickname and GitHub `noreply`
address. If either shows your real name, personal email, or a placeholder,
stop and ask for help before committing.

## 3. Create a branch and write your check-in (10 minutes)

Use your nickname in both the branch and file name so they don't collide with
anyone else's. Only work on your own branch, never directly on `main`.

```sh
git branch check-in/pixel-panda-7
git checkout check-in/pixel-panda-7
cp templates/check-in.md check-ins/pixel-panda-7.md
```

- `git branch check-in/pixel-panda-7` creates your branch. A branch is a separate
  place to work without changing `main`.
- `git checkout check-in/pixel-panda-7` switches to that branch. Run `git branch`
  by itself to list branches; the `*` marks the branch you're currently on.
- These are standard **Git** commands, not GitHub commands. The newer
  `git switch -c check-in/pixel-panda-7` creates and switches to the branch in
  one step. `git checkout -b check-in/pixel-panda-7` does the same. Use either
  the two commands above or one of these alternatives, not both.
- `cp` copies the template into a new file. If a file with your nickname already
  exists, choose a different nickname before running `cp`.

Open the downloaded `dj100-2026` folder in your editor. Open your new file under
`check-ins/`, replace its placeholders, and save it. Answer the three prompts:
something you enjoy creating, one thing you learned about Git, and something
you want to learn next. Do not edit the template or anyone else's file.

## 4. Review and commit (5 minutes)

```sh
git status
git add check-ins/pixel-panda-7.md
git diff --cached
```

- `git status` tells you which branch you're on and which files have changed.
- `git add` stages just your file, selecting it for the next commit.
- `git diff --cached` previews everything staged for that commit. If the output
  opens in a pager, press `q` to return to the prompt.

Pause here. Confirm that the diff adds only your file, that you filled in the
template, and that you didn't include any personal information. Then run:

```sh
git commit -m "Add pixel-panda-7 check-in"
git log -1 --oneline
```

`git commit` saves the staged change as a snapshot on your computer. `-m` gives
it a message. `git log -1 --oneline` shows your newest commit, with its short ID
and message. A local commit does not upload anything.

## 5. Push and submit your pull request (5 minutes)

Replace `pixel-panda-7` with your own nickname.

```sh
git push -u origin check-in/pixel-panda-7
gh pr create --repo omkarmore83/dj100-2026 --base main \
  --head check-in/pixel-panda-7 \
  --title "First check-in: pixel-panda-7" \
  --body "I added my nickname-only check-in."
```

- `git push` uploads your branch to `origin` (the shared class repo). It
  doesn't change `main`. `-u` remembers the matching branch on GitHub for
  future pushes. If Git says permission is denied, check that you accepted
  the invitation with the account shown by `gh auth status`. If a push is
  rejected, ask the instructor for help rather than force-pushing.
- `gh pr create` asks the class repository to review your work. `--base main` is
  the destination; `--head` is your branch in the same repo.
  The last two flags set the PR title and description.

Open the PR link printed by `gh`. Under **Files changed**, check that it shows
only your new file. **The open PR is your submission.** If the instructor asks
for a correction, edit the same file, repeat the review and commit steps with
a new message, then run `git push`. The same PR updates automatically.

## 6. Instructor review and wrap-up (10 minutes)

Open the class [Pull requests](https://github.com/omkarmore83/dj100-2026/pulls)
page. Open a student's PR, check **Files changed** and **Commits**, and confirm
it adds one nickname-only file with no personal details in the content or commit
metadata. For approved work, select **Create a merge commit** and confirm. Show
the new file in `check-ins/` on `main` and ask the class to explain the
difference: a **commit** saves a change, a **push** uploads it, a **PR** asks
for review, and a **merge** adds it to the class repository.
