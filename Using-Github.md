For those unfamiliar with Github, here is what you have to do to simultaneously work on a project with others. 

Firstly if you haven’t already, fork the repository and clone it. You guys have done this already with labs but just a refresher:


On Github: Click “Fork” in the top right when looking at the Code tab of the reboot-basecamp repository. (This makes your own version of the repo that you can make changes to without everyone seeing publicly. It allows for you to make “Pull Requests” so that others can review your code before merging it in with the main repository)
When viewing your fork, Click the green “<> Code” button, and copy the repository url as ssh (ex. ‘git@github.com:JosephVan403/reboot-basecamp.git’)
In your terminal, go to the directory that you would like the project and type “git clone [your repo ssh]”


Next, add the remote repository (our main repo that everyone shares) locally as upstream:
Enter the newly cloned fork (cd reboot-basecamp)
“git remote add upstream git@github.com:CMPUT301F26reboot/reboot-basecamp.git”
This allows you to push/pull to the remote main repository. This is so that you can ensure that your local code is up to date with the code that everyone else uses.
“git remote -v” 
Allows you to view the remotes you are linked to. Origin is the name of your fork remote. Upstream is the name of the main repository remote. The fetch path allows you to pull code from that remote, the push path allows you to push code to it 
Note: Never push changes to the upstream remote. Only ever push changes to origin.

Syncing local main with group repo:
“git switch main”
Switches your working branch to the main branch
“git pull upstream main”
Pulls the code from the group repo main ( aka upstream remote main branch)
“git push origin main”
Pushes this updated code to your fork remotes main (aka origin remote main branch)
Note: This should be done every time you create a new branch (feature/screen/userstory)

(Clicking Sync fork on GitHub and then running “git pull origin main” does the same thing.) 


Creating feature branch
“git switch -c feat/[user-story]”
Prajan suggested creating a feature for every user story that we work on. Since we are working by screen, you may want to create features for every screen/functionality you add.

Work, then commit
“git status”
This tells you the status of all the files you have worked on. This is important to check that the files you worked on look correct and you aren’t about to commit something you don’t want to.
“git add .”
This will add all the files worked on to being tracked so that they can be committed
‘git commit -m “[message]”’
Commits your work with a message attached. 
Note: Commit in small chunks as you go rather than one giant commit at the end. It makes it easier to follow during pull request and allows you to revert to past commits if you wish to restart.

Merge your code with main locally to fix merge conflicts
Make sure that you are checked out (viewing) your feature branch
“git fetch upstream”
“git merge upstream/main”
Fix any conflicts that arise
Note: This should be done as frequently as possible. Ideally every time you commit so long as someone has merged a Pull Request to main. This is so that you can keep your code as up to date as possible and make a final push less likely to have merge conflicts (or at least simpler merge conflicts).

Push your feature branch
“git push -u origin feat/[user-story]”
This pushes your final changes to your fork. You are not done here, because your code is not yet in the group repository. No one else can see these changes

Create the Pull Request (PR)
Open your fork on github, and you should see a message at the top that says something like “create pull request”. Click it. 
Make sure that it is merging from your feature branch on your fork, to the main branch on the group repository. 
Please add detailed comments explaining what the feature is about, what changes you made, and any other info that will make looking through the changes easier. 
Then create the pull request


Notify group chat with the link to the PR so that someone can review and merge.

Finally, cleanup. Note: Only do this after someone has merged your pull request. If you delete your branch before they do so, then your code will be a pain in the [redacted] to recover.
“git switch main”
Switches your checked out branch (the branch you are viewing) from your feature branch back to main
“git pull upstream main”
Pulls the upstream main to your local main (which now should have your code you just pushed)
“git push origin main”
Updates your fork remote main branch with this newly updated local main branch
“git branch -d feat/[user-story]”
Deletes your feature branch since, ideally, you are done with it
“git push origin --delete feat[user-sory]”
Deletes your feature branch from your remote fork.

Other notes:
Open CampsiteReservationApp in android studio, not the full repo. If you don’t it will create a bunch of files in the repos root directory that you don’t want, and I don’t think it will even build anything so you can’t run the code.
Never work on main. Always create a branch if you are about to create some code.
If you need to make changes after creating a PR, you can simply just push those changes when you are done. No need to create a new PR, it will automatically update that PR.



Terminology:
- Repository is basically just the project, referred to as upstream
- Fork is your own personal version of the repository. No one else can see changes that you make to it. Also referred to as the origin
- Remote Is the version of the repo/fork that is on github. Local is the version of the repo/fork on your laptop. When you push your changes, you are pushing your local changes to the remote.
- Branch: There is a main branch which is the main timeline of the code. Every time you want to add a feature, you create a branch, implement your code, and then merge it back to main once you have completed the feature. 


AI USE:  
- Please note that AI was involved in verifying my commands (added a few, removed some that were outdated/unnecessary)
- Fixed typos
- Formatted to appear nicely in Markdown. Was originally written in Google Docs