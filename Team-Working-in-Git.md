Work in progress!!!


 Requirements

    Git - http://git-scm.com/
    account on bitbucket.org - https://bitbucket.org/
    eclipse http://eclipse.org

In order to contribute to Debrief you should follow next steps:

1. Forking main Debrief repository

 

    enter https://bitbucket.org/ianmayo/debrief in your browser
    sign-in to bitbucket
    click the Fork button
    you can accept defaults in the "Fork ianmayo / Debrief" page and click the "Fork Repository" button

 
You will get your copy of the main Debrief repository with SSH URL as: git@bitbucket.org:haris_peco/debrief.git
Replace "haris_peco" with your bitbucket username that you will see in your Debrief page (https://bitbucket.org/<YOUR_USERNAME>/debrief)

2. Clone your repository


cd ~ // you can use some directory
git clone git@bitbucket.org:<YOUR_USERNAME>/debrief.git
cd debrief

Notice: it is your repository containing your username in the URL.
3. Create link to remote repository (main Debrief repository)


This step is obliged in order to sync your repository with main debrief repository

git remote add upstream git@bitbucket.org:ianmayo/debrief.git

The upstream reference is usual, but you can select some other valid reference.

Notice: You enter the URL of main repository here containing ianmayo, but not your username.

4. Fetch upstream repository


From your local repository enter:

git fetch upstream
git push origin

The push updates your forked repository.
Steps 1-4 are done only once (beside you move to other local machine)

5. Contributing


If you want add a new Debrief feature or fix a ticket, you would start with creating a new branch:

git checkout -b myfeature

You can use this command even you forget it and makes some change in your master branch (if you don't commit it).

5.2 Codding ...

5.3 Committing

Enter the following in your myfeature branch

git commit -a -m "My Feature"

5.4 Rebasing/syncing

The main tree can be changed during your coding. You have to rebase.

git checkout master
git pull --rebase upstream master // your remote reference is upstream
git fetch upstream // update tags from main repo
git push origin
git checkout myfeature
git rebase master

If there is a conflict you have to fix it.

5.5 Push your branch

git push origin myfeature

6. Creating the PR

    go to on your bitbucket Debrief page and select Pull Request
    select your branch and main repository branch (usually ianmayo/debrief)
    click Create Pull Request


7. Update pull request


7.1 commit all new changes

git commit -a -m "A new request"
or add in existing commit
git commit -a --amend

7.2 push branch

git push origin
or
git push origin -f // if you change existing commit

7.3 repeat the procedure 6.
You will see the message "An existing pull request will be updated" at "Create pull request" page on bitbucket.


8. Sync with main repository


You should enter these commands periodically:

git checkout master
git pull --rebase upstream master // your remote reference is upstream
git fetch upstream // update tags from main repo
git push origin

Now you can rebase your outstanding branches and update the PRs.

When your PR has been merged, you can safely remove corresponding branch in local and remote repository.

git branch -d <branch_name> //remove local branch (or git branch -D <branch_name>)

git push origin <branch_name> // remove remote branch
