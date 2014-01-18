Git is awesome, but at times not so intuitive. This is my personal little cheat sheet for some commands I think are important when working together.

### Checkout branch from other person

    git clone https://github.com/<username>/syncany
    git checkout <username's branch name>

### Merge branch from other person into local branch

Only once:

    git remote add <username> https://github.com/<username>/syncany

Whenever you merge:

    git fetch <username>
    git merge <username>/<username's branch name>


### Push new local branch to remote branch

    git push origin <new branch name>

Where `origin` is the name of the remote repository.

### Delete remote branch

    git push origin :<branchname>

Where `origin` is the name of the remote repository.

### Delete last commit entirely

    git reset --hard HEAD~1

This deletes the commit in your repo and resets your working directory to the last commit:

    git branch -v
    * sqlplayground    d2920df [ahead 1] Increase chunk size
    git reset --hard HEAD~1
    git branch -v
    * sqlplayground    abcdefa [ahead 1] Some commit before

### Set proxy for git (global)
     git config --global http.proxy <proxyhost>:8080
