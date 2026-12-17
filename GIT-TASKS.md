# Git Practice Tasks

You've been invited to this repo: https://github.com/azhar-panasa/soc-kt
Work through the levels in order. Each level teaches one idea, and each one needs the level before it.

**Rules**
- Never commit straight to `main`. Always work on a branch called `dev/<your-name>-<task>`, for example `dev/arun-about`.
- Every change reaches `main` through a Pull Request (PR) that someone else has reviewed.
- If you get stuck, run `git status` first. It usually tells you what to do next.

## Who does what

| Level | Arun | Alfred | Jos |
|-------|------|--------|-----|
| 1. First PR | `team/arun.md` | `team/alfred.md` | `team/jos.md` |
| 2. Review | Reviews Alfred's PR | Reviews Jos's PR | Reviews Arun's PR |
| 3. Website | Tasks 2 and 4 | Tasks 3 and 6 | Tasks 1 and 5 |
| 4. Conflict | Round 1 first, resolves in round 3 | Resolves in round 1, first in round 2 | Resolves in round 2, first in round 3 |
| 5. Revert | Reviews both PRs | Reverts the footer deletion | Deletes the footer |

---

## Level 0: Set up (once)

1. Accept the GitHub invitation (check your email or https://github.com/notifications).
2. Tell Git who you are:
   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
3. Clone the repo and look around:
   ```
   git clone https://github.com/azhar-panasa/soc-kt.git
   cd soc-kt
   git log --oneline --graph --all
   ```
   **Question:** who made the first commit, and which branch was merged in PR #1?

---

## Level 1: Your first branch, commit and PR

**Concepts:** branch, add, commit, push, pull request

Each person adds **their own new file**, so nobody gets in anyone's way.

```
git branch <branch-name>
git checkout <brnach-name>
```
Create `team/<name>.md` with your name, your role, and one fun fact. Then:
```
git status
git add team/<name>.md
git commit -m "Add <name> to team"
git push -u origin dev/<name>-intro
```
On GitHub, open a PR into `main`. **Don't merge it yourself.**

✅ Done when your PR is open.

---

## Level 2: Review and merge

**Concepts:** code review, extra commits on a PR, merge, pull

1. Review **one teammate's** PR: Arun reviews Alfred's, Alfred reviews Jos's, and Jos reviews Arun's. Leave at least one comment, such as "please add your team name".
2. When you get a comment on your own PR, fix it on the same branch, then commit and push again. The PR updates by itself.
3. Once your reviewer approves, merge your PR.
4. Bring everyone's work into your own copy:
   ```
   git switch main
   git pull
   ```
   You should now see every teammate's file in `team/`.

✅ Done when your PR is merged and `git pull` shows the other files.

---

## Level 3: Real changes to the website

**Concepts:** working on shared code, keeping your branch up to date

Each person does **two** tasks, one branch and one PR per task.

| # | Task | Where in `index.html` | Who |
|---|------|-----------------------|-----|
| 1 | Write real text for the About section | `<section id="about">` | Jos |
| 2 | Fix the contact email: the link and the text show different addresses | `<section id="contact">` | Arun |
| 3 | Rewrite the three feature cards | `<section class="features">` | Alfred |
| 4 | Add a 4th link, "Blog", to the nav bar | `<nav>` | Arun |
| 5 | Change the site colour from `#2c3e50` to a colour you like | `<style>` | Jos |
| 6 | Update the footer text | `<footer>` | Alfred |

Use the same review order as in Level 2 (Arun → Alfred → Jos → Arun).

Before you open the PR, catch up with `main`:
```
git switch main
git pull
git switch dev/<name>-<task>
git merge main
```

✅ Done when your PR is merged and the site still opens correctly in a browser.

---

## Level 4: A merge conflict, on purpose

**Concepts:** what a conflict is and how to resolve it

Work in **pairs**. Both of you change the **same line**: the hero heading
`<h2>Welcome to Example Site</h2>`, each to different text, each on your own branch.

Three rounds, so everyone resolves one conflict:

| Round | Person A (merges first) | Person B (resolves the conflict) |
|-------|-------------------------|----------------------------------|
| 1 | Arun | Alfred |
| 2 | Alfred | Jos |
| 3 | Jos | Arun |

Finish each round before starting the next one, and pull `main` first.

1. Person A opens a PR and merges it.
2. Person B opens a PR. GitHub says *"This branch has conflicts"*.
3. Person B fixes it on their own computer:
   ```
   git switch main
   git pull
   git switch dev/<name>-heading
   git merge main
   ```
   Open `index.html` and find the markers:
   ```
   <<<<<<< HEAD
   your version
   =======
   their version
   >>>>>>> main
   ```
   Decide on the final text and delete the marker lines. Then:
   ```
   git add index.html
   git commit
   git push
   ```
4. The PR can now be merged.

✅ Done when all three rounds are merged.

---

## Level 5: Undoing things

**Concepts:** restore, amend, revert, log

Try each of these on a practice branch:

| Situation | Command |
|-----------|---------|
| I changed a file and want to throw the change away | `git restore index.html` |
| I staged a file by mistake | `git restore --staged index.html` |
| My last commit message has a typo (not pushed yet) | `git commit --amend -m "Better message"` |
| A merged commit broke something | `git revert <commit-id>`, then open a PR |
| Who changed this line? | `git blame index.html` |
| What happened, and when? | `git log --oneline --graph --all` |

Everyone tries the table on their own practice branch.

**Team exercise:**
1. **Jos** makes a commit that deletes the footer, opens a PR, and merges it once Arun approves.
2. **Alfred** pulls `main`, finds Jos's commit with `git log --oneline`, and runs `git revert <commit-id>` on a new branch. Then he opens a PR, which Arun reviews.

✅ Done when the footer is back.

---

## Bonus (optional)

- `git stash`: put unfinished work aside, switch branches, then `git stash pop`.
- Add a `.gitignore` that ignores `*.log` and `.vscode/`.
- `git rebase main` instead of `git merge main`. Compare the two in `git log --graph`.
- Tag a release: `git tag v1.0` and `git push --tags`.

---

## Cheat sheet

```
git status                 # what's going on?
git switch -c <branch>     # new branch
git switch <branch>        # move to a branch
git add <file>             # stage a change
git commit -m "msg"        # save a snapshot
git push                   # send to GitHub
git pull                   # get the latest from GitHub
git merge main             # bring main into your branch
git log --oneline --graph  # history
```
