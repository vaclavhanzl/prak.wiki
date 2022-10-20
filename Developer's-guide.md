You are always free to fork the [prak repository](https://github.com/vaclavhanzl/prak) to your own GitHub account, do anything at will and propose pull requests the standard GitHub way.

If you are so deeply involved that you have write access to the main prak repository, then it is you who has the privilege and responsibility to keep things in order. Here are few rules we try to keep:

* The **main** branch has the best working **tested** code we have at any given moment. Nothing should go to main unless it is tested. This mostly means testing a change in some other branch first unless it is so undisputedly right, useful, urgent and safe to do that it can go directly to main. Editing the README.md in main directly on the GitHub web is currently allowed as we still tune the installation instructions. But expect the main branch to become more and more untouchable as things stabilize.

* The **v1** branch is current ugly construct we use to distribute the trained acoustic model together with code from **main**. NOTHING EVER should go to **v1** in other way then merge from **main**.

* The **develop** branch is where the important progress happens. So far is still means commits from the original developer but we will transition to doing most work in feature branches and only merge these to develop once the feature looks complete. The code in **develop** should be bona fide better than **main** but still being tested.

* Any **feature branches** are temporary working branches (with sensible name you come up with) which eventually get merged to **develop**. To make the merge easy, it is good to also start any feature branch from develop. But if you happen to base your feature branch on **main** or even on **v1**, it still can be used, maybe with some git chery-picking and teeth clenching.

## How mere user is expected to use branches
User clones the repository from GitHub, first getting **main** but immediately (according to install instructions) checking out **v1** and using it ever since. Later the user can get new versions from **v1** by a simple ```git pull```.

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

## Why this mess with v1
You are right, it is a mess and makes developer's life harder. But it is an easy hack to make life easier for the user, delivering her/him the acoustic model together with the code.

Why not to just put the acoustic model to main and develop? Well, acoustic model is big. And we expect to have better replacements in the future. Whatever is checked in to git stays forever, including all the old versions of any file, even if you see just the most recent one. And it shows on ```git clone``` times if you accumulate too much of such garbage in your git repo. In the future, we can remove the **v1** branch to prevent this (and replace it by say v2) but we could not remove commits of the acoustic models from history of **main**.

Yes, it is a mess but good compromise for the moment. Should be replaced by something better later.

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

## How to merge develop to main and v1
Assuming you merged your own feature branch to develop, or merged a pull request to develop, tested it, pushed develop to GitHub, let somebody else to test it and all looks nice and shiny, it is time to give it to users! There is nearly mechanical process to do it. You likely want to have quite separate clone in a different folder, just for this.
```
git checkout develop
git pull # maybe somebody else also merged to develop recently
git checkout main
git pull # maybe somebody merged - or edited README.md online
git merge develop
git push
git checkout v1
git pull
git merge main
git push
```






