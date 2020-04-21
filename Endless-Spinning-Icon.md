Cannot add or edit links? Read this.

## Symptoms

You've installed YOURLS, everything went fine and looks functional. However, when you try to shorten a new link, or edit an existing one, the button get a little spinning icon forever [[https://raw.github.com/YOURLS/YOURLS/master/images/loading.gif]] and nothing actually happens.

## Problem

The Ajax script loads a URL like: `http://sho.rt/admin/index_ajax.php?mode=add&url=http://longurl.com/&keyword=123`

If that URL returns anything but a well formed result, then the Ajax script dies.


## Cure

Most of the time, the problem is a **server configuration** issue.
- Check your `config.php` and your `.htaccess`.
- Check server logs
- Manually check what kind of result the Ajax URL returns (type the full URL in your browser, or use your web browser developer tools)

Most of the time, you **should not** open an issue about it. Search in closed issues.