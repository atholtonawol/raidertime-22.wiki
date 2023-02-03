# Tips for Setting Up your Development Environment and Working as a Group

Check [[Working with Others on GitHub|GitHub#working-with-others-on-github]] for more info



## Using the sync_github.sh file to sync changes

The contents of the GitHub repository do not automatically sync to the Bluehost server. You must SSH into the Bluehost server and run git commands to sync the repo to the server. To make this task faster, I created a script called `update_from_github.sh` to run the commands for you. There is another file `sync_github.sh` in the root directory of the server that simply runs `update_from_github.sh` for convenience. Each time you make a change to the repo, just run `sync_github.sh` by using the command `./sync_github.sh` to sync your changes. 

Theoretically, you could rewrite `update_from_github.sh` to automatically run each time the repo is updated.

See also: [[Website Setup and File Layout]]