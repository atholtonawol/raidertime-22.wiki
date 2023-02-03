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

These instructions apply to the GitHub website, GitHub Desktop, and most IDEs with GitHub integration. I will refer to all of these as just "GitHub". Note that the specific locations and look of buttons I describe are referring to the website, but these buttons should exist on all GitHub platforms. You can also use the command line to handle git, but that's harder and if you know how to do that I assume you don't need these instructions.

1. Create a new branch. On the Github website on the main page of your repository, you should see the number of branches listed near the top left of your file list. Click on that, then click `New branch`. Branch source is the branch you want to make changes too, which will likely be main. You can also create a new branch from the `Switch branches` tab.

2. Back on the main repository page, the `Switch branches` tab is just to the left of the number of branches. It displays the name of your current branch (probably `main` if you have not created a branch). Use this to select the branch you just created.

3. Make the desired changes to the code or any other files in the repository.

4. Once you have finished and tested your code, click on the `Pull requests` tab in the repository and create a new pull request. Select the branch you just edited and the branch you are merging into (probably `main`). The arrow between them should be pointing towards the branch you are merging into, because you are merging from one branch into the other. Click `Create pull request` and if it is able to automatically merge, you are good to go.

5. If the branches cannot automatically merge, you need to resolve the merge conflict. A conflict occurs when somebody else has pushed changes to the branch you are merging into, after you created your own branch. GitHub can't automatically know who's code should go where in the file. Resolving the conflict cannot be done easily in the website; you need to use either GitHub Desktop or an IDE with GitHub integration (You may have to do step 4 on Desktop or an IDE too). GitHub will create a version of the file that has all of the conflicting changes sectioned off using `<<<<<<<<`, `========`, and `>>>>>>>>` and labeled with the branches involved in the merge.

6. Remove the automatically generated `<<<<<<<<`, `========`, `>>>>>>>>`, and branch labels. Modify the code as needed to make both your code and other people's changes work as intended. Save your changes, close the file (might not have to close it if using an IDE with GitHub built in instead of Desktop). GitHub should now let you merge your branch.

7. Once you are finished merging your code, delete the branch you had created. Make a new branch for future changes.

I hope these instructions help you. I don't personally have much experience with merging branches and mostly wrote these steps from memory, but this should set you on the right path.

## Working with others on GitHub

* Github users must be invited to collaborate on the repository. Users can be invited in the Collaborators tab in the repository settings. Setting the repository to public simply allows others to view your code, not edit it. (Plus, it would be a very bad idea to let anybody on the internet have the ability to edit the site even if you could provide public editing access.)
* I recommend that everyone logs on to their own GitHub accounts instead of everyone logging on to the atholtonawol account. This will help keep everyone's edits separated and make it easier to track who did what.
* Dont edit files at the same time

## Ignore this

https://stackoverflow.com/questions/57547095/where-does-git-merge-fit-in-this-diagram

Git commands explanation: 
http://www.ndpsoftware.com/git-cheatsheet.html#loc=local_repo;

![](https://i.stack.imgur.com/6p3dt.png)