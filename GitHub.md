## Definitions
**Git** - A version control system. It keeps track of your history as you make changes to your code, allowing you to revert to an older version when something goes wrong. 

**Repository** - A thing that holds all your code, it's revision history and more.

**GitHub** - An online service that hosts your Git repository and allows multiple people to collaborate on a project using a single repository. [Click here for a simple description of the difference between Git and GitHub.](https://www.reddit.com/r/github/comments/g5030w/comment/fo0kmuc/)

## Integrating GitHub with an IDE

**GitHub Desktop** - A desktop app that makes it easy to sync code between your machine and a repository hosted on GitHub. By syncing code to your computer, you can install and use a proper IDE (integrated development environment, for example: Eclipse, Visual Studio Code) instead of a slow web-based one (or worse, directly editing in GitHub's text editor). 

* Many IDEs allow you to integrate GitHub directly into the IDE, meaning you might not need GitHub Desktop. How this works varies depending on what editor/IDE you are using.
* If you are developing on your own computer, I strongly recommend you install an IDE (and GitHub Desktop if your IDE does not provide GitHub integration). Sadly, school computers are locked down and the IT department refuses to let us install GitHub Desktop or any IDE besides Eclipse, so you have to use a web-based editor. School computers do have Notepad++, which can be used for writing code, but it's not ideal. Most applications also cannot be installed on a Chromebook.
* Even web-based editors often allow you to integrate themselves with GitHub, so you don't have to manually copy and paste your code into GitHub.
* GitHub has a web-based version of Visual Studio Code built right in! On any page in your repository, press `.` (period) and your repository will be opened in VS Code. It is still slower than installing the desktop version of VS Code, but it works.
* Repl.it is another option for writing code online. I personally have never liked it much since it's a bit slow, but it does have GitHub integration and you can see if it works for you.
* Semi-unrelated note: "Visual Studio" (often seen with the release year at the end of the name) and "Visual Studio Code" are two completely separate IDEs. Visual Studio is a heavier, more complicated IDE used for C++ and other languages. Visual Studio Code is a bit more general purpose, and works better for web design.

## Branches

Github repositories can be split into branches. A branch allows you to make test changes to the repository while developing, without affecting the main codebase. By default, every repository's main codebase is stored in the main branch. When you want to make a change to any file, you must create your own branch to work in. Once you are finished making your changes and know that your code works, your changes can be merged back into the main branch. If everybody were to work on the main branch at the same time, people's code would get overwritten.

For example, imagine you open a file called `login.php` to work on, and then your friend also opens `login.php`. While you type, your updates are not automatically updated in your friend's editor like they would in a program like Google Docs. Let's say that you save and close `login.php` first, and then your friend does. Since your changes were not updated in your friend's editor, when your friend saves their changes, your changes will be overwritten.

### To use branches:

1. Create a new branch. This can be done on the GitHub website, GitHub desktop, or in most IDEs with GitHub integration. On the Github website on the main page of your repository, you should see the number of branches listed near the top left of your file list. Click on that, then click `New branch`. Branch source is the branch you want to make changes too, which will likely be main. 

## Working with others on GitHub

* Github users must be invited to collaborate on the repository. Users can be invited in the Collaborators tab in the repository settings. Setting the repository to public simply allows others to view your code, not edit it. (Plus, it would be a very bad idea to let anybody on the internet have the ability to edit the site.)
* I recommend that everyone logs on to their own GitHub accounts instead of everyone logging on to the atholtonawol account. This will help keep everyone's edits separated and make it easier to track who did what.
* Dont edit files at the same time

## Ignore this

https://stackoverflow.com/questions/57547095/where-does-git-merge-fit-in-this-diagram

Git commands explanation: 
http://www.ndpsoftware.com/git-cheatsheet.html#loc=local_repo;

![](https://i.stack.imgur.com/6p3dt.png)