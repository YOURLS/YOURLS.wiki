More or less planned features. No, there's no ETA.

## When will next version be ready?

**When it's done**. No ETA. Don't ask :)

## Current versions and earlier

Check the [changelog](https://github.com/YOURLS/YOURLS/blob/master/CHANGELOG.md).

## [v1.7](https://github.com/YOURLS/YOURLS/issues?milestone=3&state=open)

- Improve security with auto-encrypted user passwords
- Support for PDO and MySQLi
- Social bookmarklets
- Use third party HTTP lib to improve the HTTP API 
- Proxy support (install YOURLS behind a proxy/firewall)
- "Phone Home" feature (collect anonymous stats)
- Bug fixes like it's raining

## [v1.8](https://github.com/YOURLS/YOURLS/issues?milestone=5&state=open)

- Cron emulation (#1233)
- Maybe convert to PDO (see [#1544](https://github.com/YOURLS/YOURLS/issues/1544?source=c#issuecomment-30623214))
- Write tons of [unit tests](https://github.com/YOURLS/YOURLS-unit-tests)

## [v2.0](https://github.com/YOURLS/YOURLS/issues?milestone=1&state=open)

- Major DB schema rework -- see [[Database Structure]]
- New design & interface
- Admin theme API (#1234)
- Maintenance mode (#221)
- Global reviewing (e.g. sync with new PHP's features)

## [Stuff that should be worked on](https://github.com/YOURLS/YOURLS/issues?milestone=4&state=open)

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
