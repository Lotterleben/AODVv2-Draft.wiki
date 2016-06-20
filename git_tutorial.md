# Getting started with git

This is not a comprehensive tutorial. The main goal is to enable you to start working on the Draft.
I've omitted a lot of nifty features and explanations on how git is structured internally for the sake of simplicity. If you want to know more about anything or find something confusing, please feel free to write me an e-mail (or open an issue about it ;) ).

## What *is* git, exactly?

Git is a distributed version control system. The "version control" part means you can store different iterations of your code (or, in our case, text) and "go back in time" by browsing between them. This can be useful if you notice you've introduced a bug, or deleted some text that you'd like to have back. The "distributed" part means you can work on your iterations locally and share them with others when you're ready, all without overwriting their changes.

Everyone runs git on their own computer to record their iterations individually (this is called a 'commit'). When they want to share their progress, they push their iterations to another git repository (in our case the repository hosted by github, https://github.com/Lotterleben/AODVv2-Draft).
Their changes are then merged seamlessly into the document, even if someone else has been editing the document at the same time.

It is important to note that GitHub is *not* git. GitHub is a place where you can set up a git repository on a (public) server to share your progress with others or track it for yourself. In addition to that, it gives you a nice web interface to browse code, open issues and add Wiki pages. BitBucket and GitLab offer the same functionality, but GitHub is currently the most popular one of the bunch.

## Okay, so how do I use that?
There are different clients that you can use. For example, [GitHub has developed a GUI for Mac and Windows](https://desktop.github.com). You can also use git on the command line (that's what I do). What you choose is a matter of preference.
In the following, I'll use screenshots of the GitHub editor and name the corresponding command line commands (you only need to use one of the two), but your editor should have buttons that do the same thing.

### Setup

First, you need to `clone` our repository. This downloads all the files contained in our repository onto your computer.

![](images/clone.png)

On the command line, you'd enter:

    git clone https://github.com/Lotterleben/AODVv2-Draft.git

You should then see something like this:

![](images/history.png)

This is an overview over all the changes that have been made recently. You're now ready to make changes to `AODVv2.mkd` using your favourite editor.

### To change/add content...
Whenever you make a change to a document, you can `add` this change to be included in the next recorded iteration. You can subsequently add changes in multiple files, or you can add, edit, and add again. It'll all be recorded as one big lump of changes. (This is the "staging area" some git tutorials talk about).

After you've made your changes, you should see something like "1 Uncommited Change" in the GitHub client. Click on that and you'll see:

![](images/add.png)

On the command line, you'd enter:

    git add path/to/file

Then, when you're satisfied with your changes, you can `commit` them. This marks them as an iteration. Check all changes you want to commit. You'll be asked to add a commit message, in which you can summarize your changes. Then click "Commit to master"

![](images/commit.png)

On the command line, you'd enter:

    git commit

(Then, vim/emacs/nano pops up and asks you for a commit message.)

Up until now, all of your activities have been local (i.e. visible only on your machine). To share your commits with others, you `push` them to the repository we're sharing on GitHub. To do this, click the `sync` button (or look for a `push` button in your client). Now you can see that your commit is also visible in the [web interface](https://github.com/Lotterleben/AODVv2-Draft/commits/master):

![](images/push.png)

On the command line, you'd enter:

    git push

(Then, vim/emacs/nano pops up and asks you for a commit message.)

Sometimes, someone else has pushed changes while you've been adding yours. In this case, you'll need to retrieve their changes from the GitHub repository before you can push your own:

TODO: git pull screenshot

On the command line, you'd enter:

    git pull

And then you can push as usual.

If it appears that someone else has been editing the same part of a document, git throws a 'merge conflict'. This means that it doesn't know how to include some changes because it doesn't know which changes are more up to date. You then need to manually tell git which set of changes is correct.

TODO: how to resolve those.

### Pull Requests
Pull requests are a way to present a specific set of changes to your Co-Authors in order to get them reviewed and merged into the Draft text. This section will walk you through the process of making the changes correctly and opening a pull request for them.

You can only open a pull request if your changes are contained in a separate branch, so it's a good idea to create this branch before you make any of the desired changes.

First, make sure that you're on the master branch (check if the little drop down menu at the top says master, pick master if it doesn't) and you've got the latest version of the `master` branch by clicking the `sync` button in the git GUI or running `git pull` in the command line.

Then, create a new branch off the master branch:

![](images/branch.png)

On the command line, you'd enter:

    git checkout -b <your branch name>

Now you can make your changes. Record each of your changes as a commit:

![](images/branch_commit.png)

On the command line, you'd enter:

    git commit

*(The little grey line below the long grey line represents your branch, with each circle representing one commit)*

When you've made all the changes you want to make, push your branch to GitHub by clicking the `publish` button (or running `git push -u <your branch name>`).

Now, you can open a Pull Request for your changes! If you visit https://github.com/Lotterleben/AODVv2-Draft, you'll notice that your branch is highlighted like this:

![](images/branch_highlight.png)

If you click on "Compare & pull request", you'll be redirected to an overview over all of your changes. You'll also be given the chance to leave a comment about what this pull request does.
*(You can find a more detailed description of the pull request interface [here](https://help.github.com/articles/using-pull-requests/))*

:bulb: If you mention the number of the issue you're trying to solve (for example by saying "fixes issue #42"), a link to said issue will appear in your pull request, and your pull request will be linked in the issue. :bulb:  

Finally, click "create pull request", and you're done!

### To comment on somebody's changes...
Let's say somebody committed something and you want to comment on it. If you go to https://github.com/Lotterleben/AODVv2-Draft/commits/master, you can see all the commits that were made. Click on the commit you want to comment and you'll see something like this:

![](https://github.com/Lotterleben/AODVv2-Draft/wiki/images/comment_1.png)

Now, if you hover above the line number you want to comment on you'll see a blue `+`. Click on that to add your comment:

![](https://github.com/Lotterleben/AODVv2-Draft/wiki/images/comment_2.png)

The person who pushed these changes will get a notification E-Mail and knows exactly which change you're talking about.

### To browse/add/comment on issues...

Issues are not an integral part of git, but github has added an interface to manage issues within a repository hosted at github.
You can use the web interface at github.com for this:

https://github.com/Lotterleben/AODVv2-Draft/issues

By default, only Open issues are shown. By clicking on `Closed`, you can also browse closed issues.
Additionally, you can specify filters to search for an issue you're looking for.

![](images/filters.png)

If you click on the title of an issue, You can see a description of the issue and its discussion. Please keep discussions in issue on-topic so your replies are easy to find in the future.

![](images/issue.png)

Labels are used to add properties to an issue (such as 'Major', 'Minor', 'wontfix' etc). Everyone in our author team can add a label to an issue by clicking on "labels" and then selecting one. Please feel free to do so.

Issues can also be assigned to somebody. We can use this feature to document who volunteered to resolve a specific issue. If you're assigned an issue, it is your responsibility to resolve it and mark it as closed.

When an issue is mentioned in a commit (for example, its URL is copy-pasted into the commit message), this will automatically be linked in the issue thread. You can look at the changes made in said commit by clicking on the link:

![](https://cloud.githubusercontent.com/assets/581552/15326613/eae55726-1c4e-11e6-9332-6a1729d8c8ba.png)

Note that you'll have to be signed in to comment on an issue.

## Additional remarks

- I know git can be a real pain in the bum. Please feel free to shout at me when something breaks and we'll figure it out together.
- There are ways to make sure changes are only made after they've been reviewed by another editor. This is usually done with a GitHub feature called **Pull Requests*, which is very nifty, but can also be a bit complicated, especially if you're a beginner. To see hat pull requests look like, you can look [here](https://github.com/RIOT-OS/RIOT/pulls) for an example-- they're basically issues with appended code. https://guides.github.com/introduction/flow/ Explains the workflow for them very nicely. If you're interested in using PRs, contact me and we'll get started. :)
- https://guides.github.com has some useful and easy to understand tutorials.
- **do not** use `git push -f` if you're not 100% sure what you're doing. You might irrevocably break things (I've been there...). If you do and you're afraid you might have broken something, contact me and I'll see what I can do. :)
- If you use git on the command line, I can highly recommend installing [scm breeze](https://github.com/ndbroadbent/scm_breeze). It makes the whole process a lot more overseeable and less confusing.
