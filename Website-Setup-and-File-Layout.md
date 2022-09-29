The 2022-23 Bluehost server is set up as follows:
<pre>
ahsraid1
 └──┬ sync_github.sh <b>(Use to sync Github to Bluehost server)</b>
    ├ public_html
    ├ index.php <b>(Do not edit!)</b>
    ├ <i>Wordpress files</i> <b>(Most start with ‘wp’, do not delete!)</b>
    └ repositories
       └──┬ update_from_github.sh
          └ raidertime-22 <b>(The Github repository)</b>
             └──┬ main.php <b>(Website homepage)</b>
		└ <i>Other website files</i>
</pre>

### `sync_github.sh`
Simply runs `update_from_github.sh`. I put `update_from_github.sh` in the repositories folder so it doesn't get lost in the root directory, and it’s clear to future classes that we made it to do something. `sync_github.sh` exists to make it more convenient to sync Github changes to the Bluehost server.

Run it with `./sync_github.sh` after connecting to the server with SSH.