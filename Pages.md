YOURLS has a little known -- yet fancy -- feature to route users to custom content you create: **Pages**.

## What is a "Page"

A page is PHP aware and YOURLS aware custom content.

See for instance http://yourls.org/examplepage and its source: https://github.com/YOURLS/YOURLS/blob/master/user/pages/examplepage.php

It's a convenient way to create simple pages (about your team, corporate info, ...) and route to them as if they were short URLs created with YOURLS

## How to create a Page

* In `user/pages/`, create a new PHP file, for instance `about.php`
* Put content in this file (HTML, PHP code, YOURLS stuff...)

That's all. This page is now viewable at `http://yoursite/about` (no `.php` extension).

### I have a `pages/` directory in YOURLS root, not in `user/`

Previous versions of YOURLS used to have the pages folder located in the root directory. You can simply move the directory into the `user/pages/` folder and everything should work fine.

If for some reason you want to keep your pages located in the root directory (for example, tons of pages and you don't want to edit them all to update your hardcoded `include()` paths), you can simply use this [simple plugin](https://gist.github.com/ozh/715b9ecf34517717318a3a687252d286) for backward compatibility.