You are always free to fork the [prak repository](https://github.com/vaclavhanzl/prak) to your own GitHub account, do anything at will and propose pull requests the standard GitHub way.

If you are so deeply involved that you have write access to the main prak repository, then it is you who has the privilege and responsibility to keep things in order. Here are few rules we try to keep:

* The **main** branch has the best working **tested** code we have at any given moment. Nothing should go to main unless it is tested. This mostly means testing a change in some other branch first unless it is so undisputedly right, useful, urgent and safe to do that it can go directly to main. Editing the README.md in main directly on the GitHub web is currently allowed as we still tune the installation instructions. But expect the main branch to become more and more untouchable as things stabilize.

* The **develop** branch is where the important progress happens. This used to mean commits from the original developer but now we transitioned to doing most work in feature branches and only merge these to develop once the feature looks complete. The code in **develop** should be bona fide better than **main** but still being tested.

* Any **feature branches** are temporary working branches (with sensible name you come up with) which eventually get merged to **develop**. To make the merge easy, it is good to also start any feature branch from develop. But if you happen to base your feature branch on **main**, it still can be used.

## How mere user is expected to use branches
User clones the repository from GitHub, getting **main** and using it ever since. Later the user can get new versions by a simple ```git pull```.

## How developer is expected to use branches
Developer is expected to have **develop** checked out and have an acoustic model manually added to the working tree but NOT committed to git (so the acoustic model always shows as "Untracked" if you do ```git status```). The acoustic model is a file like ```acmodel/*.pth``` and you can obtain it (you guessed it, did not you?) by temporarily checking out the **v1** branch, copying the file somewhere aside, checking out **develop** and putting the file back where it was (but now untracked, meaning not being touched by git in any way).

When developer starts to work on a new feature (or, more likely, after (s)he modified some files and realized that the modification is useful and should be finished as a feature), the developer does
```
git checkout -b sensible_featurebranch_name
```
and continues with usual work using
```
git add FILE_I_CHANGED
git commit -m "DESCRIBE WHAT CHANGED"
```
maybe repeatedly and finally when things look good
```
git push
```
The push will fail (because the feature branch is not yet connected with the upstream repository) but git will propose you the right command which you can just paste to the terminal.

## How to change from a mere user to developer
You likely cloned the prak repository using ```https://``` version of the URL. You can see it using
```
git remote -v
```
To push, you need the ```git@``` version. You can certainly remove the prak directory and clone again but you likely made some code changes already. You can just change the URL in your existing repository:
```
git remote set-url origin git@github.com:YOURGITNAME/prak.git
```
You can get the whole URL from a green Code button (after you log in to GitHub).

If you do not have a GitHub account, you need to make it of course and create and install ssh keys (that's the hassle you avoided long ago by just using the https URL to clone).

## How to merge develop to main
Assuming you merged your own feature branch to develop, or merged a pull request to develop, tested it, pushed develop to GitHub, let somebody else to test it and all looks nice and shiny, it is time to give it to users! There is nearly mechanical process to do it. You likely want to have quite separate clone in a different folder, just for this.
```
git checkout develop
git pull # maybe somebody else also merged to develop recently
git checkout main
git pull # maybe somebody merged - or edited README.md online
git merge develop
git push
```






