Tips and must-do things if you run a public shortening interface.

_This page is a draft_.

## Public Interface

Provided sample. Customize. Examples.

## Public API

Provided sample. Attention if custom API actions.

## Spam

You'll have spam. Install anti spam plugins. See [[Plugin List]]

Also, read this: http://blog.yourls.org/2013/03/getting-spam-links-in-yourls-read-this/

## Protocols

Out of the box, YOURLS 1.6+ allows URLs with common protocols such as `ftp://`, `mailto:`, `ssh://` or `facetime://`. This is neat if you trust users, this is most likely unwanted if anyone can shorten links.

### Global

To **globally** enforce a custom set of allowed protocols and blacklist all others, just add the following at the end of your `config.php`:

```php
$yourls_allowedprotocols = array( 'http://', 'https://', 'facetime://' );
```

### Depending on the user and context

To contextually enforce depending on the user (logged in or not), use a plugin such as [Custom Protocols](https://github.com/YOURLS/custom-protocol)

## Performance

Often asked: what kind of server do I need. Short answer: depends on traffic & usage

- shortening = XX read queries & YY write queries
- redirection = ZZ read queries & NN write queries

Reduce queries with no logging, cache plugins.
