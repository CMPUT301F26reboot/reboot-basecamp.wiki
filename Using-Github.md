# Git Workflow Guide

For those unfamiliar with GitHub, here is what you have to do to work on the project at the same time as everyone else.

---

## 1. Fork and clone the repository

If you haven't already, fork the repository and clone it. You've done this already in labs, but here's a refresher:

1. **Fork:** On GitHub, click **Fork** in the top right while viewing the **Code** tab of the `reboot-basecamp` repository.
   This makes your own version of the repo that you can make changes to without affecting the group repo. It lets you make **Pull Requests** so that others can review your code before it's merged into the main repository.
2. **Copy your fork's URL:** While viewing your fork, click the green **<> Code** button and copy the repository URL as **SSH** (e.g. `git@github.com:JosephVan403/reboot-basecamp.git`).
3. **Clone:** In your terminal, go to the directory where you want the project and run:

   ```bash
   git clone <your-fork-ssh-url>
   ```

---

## 2. Add the group repository as `upstream`

Enter the newly cloned fork:

```bash
cd reboot-basecamp
```

Add the group repository (the main repo everyone shares) as a remote called `upstream`:

```bash
git remote add upstream git@github.com:CMPUT301F26reboot/reboot-basecamp.git
```

This lets you pull from the group repository so your local code stays up to date with the code everyone else is using.

To view the remotes you're linked to:

```bash
git remote -v
```

- **origin** is your fork.
- **upstream** is the group repository.
- The **fetch** path is where you pull code from; the **push** path is where you push code to.

> **Note:** Never push changes to `upstream`. Only ever push to `origin`.

---

## 3. Sync your local `main` with the group repo

```bash
git switch main
```
Switches your working branch to `main`.

```bash
git pull upstream main
```
Pulls the code from the group repo's `main` branch (the `upstream` remote's `main`).

```bash
git push origin main
```
Pushes the updated code to your fork's `main` branch (the `origin` remote's `main`).

> **Note:** Do this every time you create a new branch (feature / screen / user story).
>
> Clicking **Sync fork** on GitHub and then running `git pull origin main` does the same thing.

---

## 4. Create a feature branch

```bash
git switch -c feat/<user-story>
```

Prajan suggested creating a feature branch for every user story we work on. Since we're working by screen, you may want to create a branch for every screen/functionality you add.

---

## 5. Work, then commit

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

## 6. Merge the latest `main` into your branch

Make sure you're checked out on (viewing) your feature branch, then run:

```bash
git fetch upstream
git merge upstream/main
```

Fix any conflicts that come up.

> **Note:** Do this as often as possible, ideally every time you commit, as long as someone has merged a pull request into `main`. This keeps your code up to date and makes your final push less likely to have merge conflicts (or at least makes them simpler).

---

## 7. Push your feature branch

```bash
git push -u origin feat/<user-story>
```

This pushes your changes to your fork. **You're not done yet:** your code is not in the group repository, so no one else is working with these changes.

---

## 8. Create the Pull Request (PR)

1. Open your fork on GitHub. You should see a banner at the top with a button like **Compare & pull request**. Click it.
2. Make sure it's merging **from your feature branch on your fork** **into the `main` branch on the group repository**.
3. Add a detailed description explaining what the feature is about, what changes you made, and any other info that makes reviewing the changes easier.
4. Click **Create pull request**.
5. Post the link to the PR in the group chat so someone can review and merge it.

---

## 9. Clean up (IMPORTANT: only perform after your Pull Request has been accepted)

> **Important:** Only do this **after** someone has merged your pull request. If you delete your branch before then, your code will be a pain to recover.

```bash
git switch main
```
Switches your checked-out branch (the branch you're viewing) from your feature branch back to `main`.

```bash
git pull upstream main
```
Pulls the group repo's `main` into your local `main` (which should now include the code you just merged).

```bash
git push origin main
```
Updates your fork's `main` branch with your newly updated local `main`.

```bash
git branch -d feat/<user-story>
```
Deletes your local feature branch, since you're done with it.

```bash
git push origin --delete feat/<user-story>
```
Deletes your feature branch from your fork on GitHub.

---

## Other notes

- **Open the `CampsiteReservationApp` folder in Android Studio, not the full repo.** Otherwise it creates a bunch of unwanted files in the repo's root directory, and it won't build, so you can't run the app.
- **Never work on `main`.** Always create a branch before you start writing code.
- **Updating a PR:** If you need to make changes after creating a PR, just commit and push them to the same branch. There's no need to create a new PR; it updates automatically.

---

## Terminology

- **Repository:** Basically just the project. The group repository is referred to as **upstream**.
- **Fork:** Your own personal copy of the repository. Changes you make there don't affect the group repo. Also referred to as **origin**.
- **Remote vs. local:** The remote is the version of the repo/fork on GitHub. Local is the version on your laptop. When you push, you're sending your local changes to the remote.
- **Branch:** `main` is the main timeline of the code. Whenever you want to add a feature, you create a branch, implement your code, and merge it back into `main` once the feature is complete.



AI USE:  
- Please note that AI was involved in verifying my commands (added a few, removed some that were outdated/unnecessary).
- Fixed typos and reworded some things.
- Formatted to appear nicely in Markdown. Was originally written in Google Docs.