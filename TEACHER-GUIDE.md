# Instructor guide

## Goal and format

In a 45-60 minute introductory class, each eligible student creates one commit
and opens one pull request. No programming is required. Prefer the browser route
for a first class; use the terminal route when Git and authentication are ready.

## Prepare before class

- Share https://github.com/omkarmore83/dj100-2026.
- Confirm account eligibility and any required parent/guardian or school approval.
  GitHub generally requires age 13 or older; local requirements may be higher.
  Never ask students to misstate their age or share an account/password.
- Review public-repository implications with students and guardians as appropriate.
  Usernames, profiles, commits, PRs, comments, and student branches are public.
  Use classroom nicknames, but do not promise anonymity.
- Have students choose unique nicknames without collecting personal details in
  this repository. Check existing branches and filenames to avoid collisions.
- Protect `main` before inviting students. Test the branch-to-PR exercise with
  an eligible account that has collaborator access but is not a repository
  admin. Check school network access and browser sign-in before the lesson.
- For the terminal route, prepare Git, authentication, and private noreply commit
  email settings in advance. Do not collect students' credentials.

### Protect `main` and invite students

1. In the class repository, open **Settings > Rulesets > New ruleset > New
   branch ruleset**. Name it `Protect classroom main`, set enforcement to
   **Active**, and target only `main` (choose **Include default branch** if
   `main` is the default).
2. Turn on **Restrict updates**, **Require a pull request before merging**,
   **Restrict deletions**, and **Block force pushes**. On the bypass list, add
   **Repository administrators** and set their bypass to **For pull requests
   only**. Do not add the write role. This lets the instructor merge through a
   PR while students can push branches but cannot update or merge into `main`.
3. Under **Settings > Collaborators**, select **Add people** and invite the
   test account first. Once the invitation is accepted, confirm that the test
   collaborator can push a `check-in/...`
   branch and open a PR, but cannot push to `main` or merge the PR. Confirm
   that the instructor can merge it. If the protections aren't working, don't
   grant student write access yet; use the offline exercise.
4. Once the test passes, invite each eligible student's GitHub username.
   Students must accept the invitation with the same account they use for
   the exercise. Do not list usernames in the repository.

The branch names are a convention, not separate permissions. Collaborators
can also edit unprotected branches other than their own, so invite only
expected participants and remove their write access when the exercise is over.

See GitHub's guides to [creating rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)
and [inviting collaborators](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/inviting-collaborators-to-a-personal-repository).

## Suggested lesson

| Time | Activity |
| --- | --- |
| 0-5 min | Explain public sharing, nicknames, and the goal. |
| 5-12 min | Demonstrate repo, clone, commit, branch, PR, and merge. |
| 12-17 min | Model creating one check-in and inspecting its diff. |
| 17-35 min | Students follow the README or terminal exercise. |
| 35-45 min | Review PRs, request one small correction if useful, and merge. |
| 45-60 min | Discuss the history and try the optional second contribution. |

Use an analogy: a commit is a labeled save point; a pull request is asking to
include your work in the shared project. A clone is a local copy; a branch is
a separate line of work within the same repo.

## Review each pull request

Confirm the PR adds only `check-ins/<nickname>.md`, uses a unique nickname, fills
in the template, and contains no personal information or inappropriate content.
Check commit metadata as well as file content for unintended personal details.
Do not run code or download attachments from unexpected submissions.

Leave a short, encouraging review. If a fix is needed, ask the student to update
the same branch so they see that a PR can contain more than one commit.
Use GitHub's **Create a merge commit** option when merging to retain students'
individual commits, then show the new file and commit history on `main`.

Public repositories can receive unsolicited contributions. Only merge expected
class work after review. There is no workflow that automatically merges PRs.

## If personal information is published

Pause the contribution and follow your school's safeguarding process. Removing
the text in a new commit is not enough: it remains in older commits, PR views,
and possibly forks or copies. Follow GitHub's
[sensitive-data removal guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
and contact GitHub Support if needed. Do not repeat the information in comments.
If a credential was exposed, revoke it immediately.

## Offline alternative: no GitHub account

Students who are not eligible for GitHub or cannot participate publicly can
complete the same learning objective locally without publishing anything.

On a teacher-prepared computer with Git installed, create a separate local
practice folder and initialize it:

```sh
mkdir git-practice
cd git-practice
git init -b main
git config user.name "Classroom Learner"
git config user.email "learner@example.invalid"
```

Create `hello.md` in an editor containing a fictional nickname and one thing
learned. Then run:

```sh
git status
git add hello.md
git diff --cached
git commit -m "Add my first check-in"
git log --oneline
```

Change one sentence, stage it, and commit again. Discuss the two save points.
Do not add a remote or push this practice repository. Demonstrate a PR from the
teacher's account using only fictional example content.

## Completion check

The student can explain a commit, show their saved change, and distinguish a
local commit from a GitHub pull request. For online participants, the submitted
PR is their check-in; merge timing should not affect completion.
