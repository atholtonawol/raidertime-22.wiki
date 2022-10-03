## Difference between .html and .php files

* As far as I can tell, HTML and PHP files are exactly the same, except that PHP files have PHP code somewhere in them.
* I think this means that you could have a PHP file with just HTML and no PHP code in it
* You can’t put PHP code in a file with a .html extension. The server won’t run it.
* **For most information in this wiki, anything where I mention HTML files also applies to PHP files.** The inverse isn’t always true, as many times when I refer to PHP, I will specifically be talking about PHP code and not general website information. 


## File paths (read this to put images in the site)

**THIS INFO IS OUTDATED. The issue was fixed by adding the line `<base href="repositories/raidertime-22/" target="_blank">` between the `<head>` tags in `index.php`. File paths *do not* need to start with `repositories/raidertime-22`.**

This may only apply to file paths in HTML. Further testing is needed to see if this applies to PHP/Javascript too.

TLDR - File paths are case sensitive. All file paths in your code should start with the repositories folder: `repositories/raidertime-22/.../myfile`
* Normally when linking to an image or other file in an HTML file, you either need to use the absolute file path or the local file path to the image.
* Absolute file paths start from the root (top) directory:  
`/home4/ahsraid1/public_html/repositories/raidertime-22/assets/myimage.png`
* Local file paths start from the folder containing the HTML file. If your HTML file is `/home4/ahsraid1/public_html/repositories/raidertime-22/main.php`, then the local file path to the same image is just `assets/myimage.png`.
* However, because of the way the site works by having `public_html/index.php` import the main page from `public_html/repositories/raidertime-22/main.php`, the local file path must start from the directory containing `index.php`, not `main.php`:  
`repositories/raidertime-22/assets/myimage.png`


## Embedding the contents of another HTML/PHP file into a site (PHP `include`/`require` vs HTML `iframe`)

TLDR - Use PHP’s `require`. Don't use HTML’s `iframe`.

### Example use of embedding the content of another file into your page:

The website will have a menu bar at the top. This menu bar will appear on every page. Say we hard code this menu bar into every single page. If we want to make changes to it, we will have to edit every single HTML/PHP file to apply the change to every page. Instead, we can have one `menu.html` file that every single other page embeds in their site. When you edit the single file `menu.html`, every page that embeds it will have the edits reflected when you view them.

### `include`/`require` (PHP):

`include “filepath”;`

`require “filepath”;`

* Takes all the text, code, and markup of the file you are including and inserts it into the page that uses the include statement. 
* `include` produces a warning if it is unable to find/access `“filepath”`, while `require` will produce an error and stop the script from running. 
* Prefer the use of `require` so that if anything goes wrong, we won’t miss it because `include` didn’t produce an error

### `iframe` (HTML):

iframe: "inline frame"

`<iframe src="url"></iframe>`
* Replace URL with the path to the file you are trying to embed. You don't need to put anything between `<iframe>` and `</iframe>`.
* An `iframe` creates a whole new browser window within your page, and loads the URL in that new browser window.
* There are options to specify the width, height, and border width of the `iframe`.

### Use `require` over `iframe`:

* Because of the way `iframe` creates a new browser within the page, when you click on a link in the `iframe`, the page the link leads to will only load within the `iframe`, instead of in your whole browser window.
* More detailed explanation of why to use `require`/`include`: https://stackoverflow.com/questions/19281789/what-is-the-common-practice-to-choose-between-iframe-and-php-include




