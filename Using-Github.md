# Git Workflow Guide

For those unfamiliar with GitHub, here is what you have to do to work on the project at the same time as everyone else.

We all work directly in the group repository. Everyone makes their own **branch** for each feature, and branches get merged into `main` through **Pull Requests** so someone can review the code first.

---

## 1. Clone the group repository

If you haven't already, clone the group repo:

1. **Copy the repo's URL:** On the group repository's GitHub page, click the green **<> Code** button and copy the URL as **SSH** (`git@github.com:CMPUT301F26reboot/reboot-basecamp.git`).
2. **Clone:** In your terminal, go to the directory where you want the project and run:

   ```bash
   git clone git@github.com:CMPUT301F26reboot/reboot-basecamp.git
   ```

3. Enter the project:

   ```bash
   cd reboot-basecamp
   ```

To check which remote you're linked to:

```bash
git remote -v
```

You should see **origin** pointing at the group repository. That's the only remote you need.

> **Already cloned your fork from before?** See [Switching over from a fork](#switching-over-from-a-fork) at the bottom.

---

## 2. Sync your local `main` with the group repo

```bash
git switch main
```
Switches your working branch to `main`.

```bash
git pull origin main
```
Pulls the latest code from the group repo's `main` branch.

> **Note:** Do this every time you create a new branch (feature / screen / user story), so your branch starts from the newest code.

---

## 3. Create a feature branch

```bash
git switch -c feat/<user-story>
```

Prajan suggested creating a feature branch for every user story we work on. Since we're working by screen, you may want to create a branch for every screen/functionality you add.

Use a clear name so everyone can tell whose work is whose, e.g. `feat/user-campsite-details-screen`. Use `fix/<description>` for bug fixes.

> **Note:** Since everyone's branches now live in the same repo, **don't commit to someone else's branch** without asking them first.

---

## 4. Work, then commit

```bash
git status
```
Shows the status of all the files you've worked on. Check this to make sure the files look correct and you aren't about to commit something you don't want to.

```bash
git add .
```
Stages all the files you've worked on so they can be committed.

```bash
git commit -m "Your message here"
```
Commits your work with a message attached.

> **Note:** Commit in small chunks as you go rather than one giant commit at the end. It makes the pull request easier to follow and lets you revert to a past commit if you want to restart.

---

## 5. Merge the latest `main` into your branch

Make sure you're checked out on (viewing) your feature branch, then run:

```bash
git fetch origin
git merge origin/main
```

Fix any conflicts that come up.

> **Note:** Do this as often as possible, ideally every time you commit, as long as someone has merged a pull request into `main`. This keeps your code up to date and makes your final push less likely to have merge conflicts (or at least makes them simpler).

> **Tip:** If git opens a strange editor (Vim) asking for a merge message, press **Esc**, type `:wq`, and press **Enter**. To skip it entirely, use `git merge origin/main --no-edit`.

---

## 6. Push your feature branch

```bash
git push -u origin feat/<user-story>
```

This pushes your branch to the group repo. The `-u` only needs to be used the first time; after that, plain `git push` works.

**You're not done yet:** your code is on GitHub, but it isn't in `main`, so no one else is working with these changes.

---

## 7. Create the Pull Request (PR)

1. Open the group repository on GitHub. You should see a banner at the top with a button like **Compare & pull request** for your branch. Click it.
   (If the banner isn't there, go to the **Pull requests** tab → **New pull request**.)
2. Make sure **base** is `main` and **compare** is your feature branch.
3. Add a detailed description explaining what the feature is about, what changes you made, which user stories it covers, and any other info that makes reviewing the changes easier.
4. Click **Create pull request**.
5. Post the link to the PR in the group chat so someone can review and merge it.

---

## 8. Clean up (IMPORTANT: only perform after your Pull Request has been accepted)

> **Important:** Only do this **after** someone has merged your pull request. If you delete your branch before then, your code will be a pain to recover.

On the merged PR's page on GitHub, click **Delete branch** to remove it from the group repo. Then, in your terminal:

```bash
git switch main
```
Switches your checked-out branch (the branch you're viewing) from your feature branch back to `main`.

```bash
git pull origin main
```
Pulls the group repo's `main` into your local `main` (which should now include the code you just merged).

```bash
git branch -d feat/<user-story>
```
Deletes your local feature branch, since you're done with it.

```bash
git fetch --prune
```
Cleans up your local list of branches that have been deleted on GitHub.

---

## Other notes

- **Open the `CampsiteReservationApp` folder in Android Studio, not the full repo.** Otherwise it creates a bunch of unwanted files in the repo's root directory, and it won't build, so you can't run the app.
- **Never work on `main`, and never push to `main`.** Always create a branch before you start writing code, and get your code into `main` through a pull request. Since everyone now has push access to the group repo, it's easy to push to `main` by accident, so double-check which branch you're on with `git status` before pushing.
- **Updating a PR:** If you need to make changes after creating a PR, just commit and push them to the same branch. There's no need to create a new PR; it updates automatically.

---

## Switching over from a fork

If you already cloned your fork using the old instructions, you don't need to re-clone. Point `origin` at the group repo and remove `upstream`:

```bash
git remote set-url origin git@github.com:CMPUT301F26reboot/reboot-basecamp.git
git remote remove upstream
git fetch origin
```

Check that it worked with `git remote -v`. Both lines should show the group repo.

If you have a feature branch in progress, commit your work and push it to the group repo:

```bash
git push -u origin feat/<user-story>
```

Then continue from [step 5](#5-merge-the-latest-main-into-your-branch). If you already opened a PR from your fork, close it and open a new one from your branch on the group repo. Your fork on GitHub can be deleted once nothing is left on it that you need.

---

## Terminology

- **Repository:** Basically just the project. The group repository is referred to as **origin**.
- **Remote vs. local:** The remote is the version of the repo on GitHub. Local is the version on your laptop. When you push, you're sending your local changes to the remote.
- **Branch:** `main` is the main timeline of the code. Whenever you want to add a feature, you create a branch, implement your code, and merge it back into `main` once the feature is complete.
- **Pull Request (PR):** A request to merge your branch into `main`. It lets teammates review your changes before they become part of everyone's code.




AI USE:  
- Please note that AI was involved in verifying my commands (added a few, removed some that were outdated/unnecessary).
- Fixed typos and reworded some things.
- Formatted to appear nicely in Markdown. Was originally written in Google Docs.