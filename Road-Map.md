More or less planned features. No, there's no ETA.

## When will next version be ready?

**When it's done**. No ETA. Don't ask :)

## Current versions and earlier

Check the [changelog](https://github.com/YOURLS/YOURLS/blob/master/CHANGELOG.md).

## Version 1.7

- Improve security with auto-encrypted user passwords
- Support for PDO and MySQLi
- Social bookmarklets
- Use third party HTTP lib to improve the HTTP API 
- "Phone Home" feature (collect anonymous stats)

## Version 1.8

- Cron emulation (#1233)

## Version 2.0

- Major DB schema rework -- see [[Database Structure]]
- New design & interface
- Admin theme API (#1234)
- Maintenance mode (#221)

## Stuff that should be worked on

There are things that would greatly or nicely improve YOURLS. When is still undecided, but at any time if you feel like working on one of them, please get in touch :) See [CONTRIBUTING](https://github.com/YOURLS/YOURLS/blob/master/CONTRIBUTING.md).

- A more sophisticated stat Dashboard
- User management (multi user, user roles, no more plain text passwords in config file), see #1255
- Multisite feature (one install to manage several domains)
- Complete installer with no more `config.php` editing (#1254)
- Archiving hit logs by day/month/year to save DB space (needs cron support I guess) (#372)
- OAuth, possibly in a core plugin. See http://dev.bitly.com/authentication.html
- Exporter / Importer (from awe.sm, bitly, less, zipsme...)
- Unit tests?
- Option management. No more `config.php` editing at all.
- Proper time zone management. See Issue #1344 and Issue #1321.
- File editor (for plugins & themes)

