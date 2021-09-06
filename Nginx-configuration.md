What your `yourls.conf` file for YOURLS should look like.

**The server configuration can differ from one install to another, depending on your needs (and if you elect to run nginx you're supposed to be able to adapt the configuration based on these needs).**

## The basic Nginx _server_ configuration

```nginx
server {

  # HTTP over IPv4 & IPv6
  listen 80;
  listen [::]:80;

  # HTTPS over IPv4 & IPv6
  # MUST BE EDITED TO REFLECT YOUR CONFIGURATION
  listen 443 ssl;
  listen [::]:443 ssl;
  ssl_certificate     example.com.crt;
  ssl_certificate_key example.com.key;

  # Server names
  # MUST BE EDITED TO REFLECT YOUR CONFIGURATION
  server_name example.com www.example.com;

  # Root directory
  # MUST BE EDITED TO REFLECT YOUR CONFIGURATION
  root /path/to/yourls/files;

  # Rewrites
  location / {
    try_files $uri $uri/ /yourls-loader.php$is_args$args;
    # if YOURLS is installed in a subdirectory, change the path
    # to yourls-loader.php accordingly, eg
    # try_files $uri $uri/ /subdir/yourls-loader.php$is_args$args;
  }

  # PHP engine
  location ~ \.php$ {
    include fastcgi.conf;
    # OR
    # include fastcgi_params;
    
    fastcgi_index index.php;
    
    # MUST BE EDITED TO REFLECT YOUR CONFIGURATION
    fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
  }

}
```

## Note ([source](https://github.com/YOURLS/YOURLS/issues/2549#issuecomment-589040063))

- By design, this configuration will throw an error 403 "forbidden" on your bare YOURLS `server_name` domain: it will not answer with an index file on the bare domain, nor on any sub-directory (such as `/admin`), unless you manually specify `/admin/index.php` (example: `https://your.yourlsdomain.tld/admin/index.php`).
- If you'd like to have YOURLS answer on your bare domain, you likely want to have a look at [[Private or Public]].



## Bonus tricks

You may look at [H5BP Server Configs](https://github.com/h5bp/server-configs-nginx) for tricks and tips regarding your Nginx global file configuration. This may suit your needs or improve your overall experience.
