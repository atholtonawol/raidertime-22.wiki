* Windows: Press start, type `cmd` and open the command prompt
* If you are copy/pasting the commands, be careful not to copy an extra space before/after the command. To paste in the Windows command prompt, right click on the window. `Control+V` does not work. `Control+C` does, but if you use it while the command prompt is running a command, it may cause the current action to immediately stop without finishing.
* Note: I will be using the terms command prompt, console, and terminal interchangeably.
* Tip: While using the console, instead of retyping a command you have already run once, you can press up to autofill your last used command. If you keep pressing up/down, you can go through your whole history of previously used commands.

## Basic commands

**Notes:**

`<arguments>` are required, `[arguments]` are optional

Do not put the brackets around the arguments when you use the commands.

**Commands:**

`cd <directory>` - Move into another directory (to move up into the directory above your current one, type `cd ..`). A directory is another name for a folder.

`dir` (Windows) / `ls` (Linux) - List all files and directories (folders) in a directory. The Raider Time site (the Bluehost server) is hosted on a Linux server.

`cp <file> <destination>` - Copy a file to the destination

`mv <file> <destination>` - Move a file to the destination. Can be used to rename files, by specifying a new filename in place of a destination

`rm <file> [-r]` - Deletes a file. ***Cannot be undone, there is no recycle bin.*** Add `-r` if you are deleting a directory.

`ssh <user>@<server ip/url>` - Connect to an external machine’s terminal, such as the Bluehost server. See the [SSH](https://github.com/atholtonawol/raidertime-22/wiki/Command-Prompt-and-SSH#ssh) section below.


## Make a bash script executable

You have to do this to run scripts like `sync_github.sh` or `update_from_github.sh` on Linux. (These two files have already been made executable, you don't have to follow this process for them.) This only needs to be done once per file.

`chmod +x <filename>`

Run script with `./<filename>`


## SSH

`ssh <user>@<server ip/url>` - Connect to an external machine’s terminal, such as the Bluehost server. This lets you run commands on the server machine. 

* The first time you connect to a server, it will ask for a confirmation. Say yes, then type the password.
* Note that when you type the password, no characters will appear on screen, not even *. It’s not a glitch, that’s what's supposed to happen.
* Press Ctrl+D to disconnect from the server
* School Chromebooks don't have access to a terminal. If you open a repl in repl.it, there is a tab called Shell with a terminal you can use.
* If you are using SSH on repl.it's terminal, it may ask you to install SSH when you run the command. Say yes.
* The login details for the Bluehost server are in the Google folder under `Useful Documents/Logins`. 
* *Don't put login details on the wiki. This wiki is publicly accessible and anybody can see it.*



## Copy contents of Github to the server:
Modify instructions as needed. After following these steps, your changes should be reflected when you refresh the website. Sometimes, even refreshing wont update the site with your changes. In this case, open your browser's settings and clear the cache to force the site to reload.

1. Open command prompt

Run: `ssh ahsraid1@ahsraidertime.org`

Password: `AtholtonRT2122!`

2. Use the sync script to clone the repo to the server, OR follow the manual steps below (not recommended)

Run: `./sync_github.sh`

### Manually
2. Go to repositories directory:

`cd public_html/repositories`

3. Delete existing repo folder. Run this command, then type y twice to confirm the delete. **Be careful, deleting a file cannot be undone!**

`rm raidertime-22 -r`

4. Clone repo from Github:

`git clone https://github.com/atholtonawol/raidertime-22.git`

## Ignore this

Using a Windows bat script to download/upload to Github in place of Github Desktop doesnt work

bat file on local windows machines - sync.bat:
ssh [ahsraid1@ahsraidertime.org](mailto:ahsraid1@ahsraidertime.org) “./sync_github[.sh??]”



make a script that can download everything from github to the local machine

maybe make an addition to sync.bat that uploads everything from the local machine to the github before copying the github to the server

alternatively, have everyone use live weave, gitpod


Gitpod:
Give all permissions to access github under settings, integrations
Install extension PHP tools, PHP debug
