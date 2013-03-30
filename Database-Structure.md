# Proposed DB schema for YOURLS 1.6

# DB in YOURLS 1.5 and prior

Weak, performance and disk space wise, and does not allow to easily add new features. Need to improve.

[[images/yourls-db-15.png]]


# DB in YOURLS 1.6

[[images/yourls-db-16.png]]


**Update:** Columns `*meta_type` will be renamed `*_meta_key`. Having key-value pairs sounds better than type-value.

More details on the [related blog post](http://blog.yourls.org/2012/10/working-on-yourls-1-6-the-next-db-structure/)

For the record, earlier reflexions: [version 1](http://yourls.googlecode.com/files/yourls-db.jpg) and [version 2](http://yourls.googlecode.com/files/yourls-db-v2.jpg)
