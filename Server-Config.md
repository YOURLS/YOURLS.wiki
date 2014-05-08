Webserver Configuration
=======================

Apache
------

If you are using Apache, make sure `mod_rewrite` is enabled and use the
following `.htaccess` file:

```apache

<IfModule mod_rewrite.c>
    Options -MultiViews

    RewriteEngine On
    #RewriteBase /path/to/app
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^ yourls-loader.php [QSA,L]
</IfModule>

```

If your site is not at the webroot level you will have to uncomment the
`RewriteBase` statement and adjust the path to point to your directory,
relative from the webroot.

Alternatively, if you use Apache 2.2.16 or higher, you can use the
[FallbackResource directive](http://www.adayinthelifeof.nl/2012/01/21/apaches-fallbackresource-your-new-htaccess-command/)
so make your `.htaccess` even easier:

```apache

FallbackResource /yourls-loader.php

```

If your site is not at the webroot level you will have to adjust the path to
point to your directory, relative from the webroot.

nginx
-----

If you are using nginx, configure your vhost to forward non-existent
resources to `yourls-loader.php`:

```nginx

server {

    # try other files first and go to our front controller if none of them exists
    location / {
        try_files $uri $uri/ @site;
    }

    #return 404 for all php files as we do have a front controller
    location ~ \.php$ {
        return 404;
    }

    # rewrite to our front controller
    location @site {
        fastcgi_pass   unix:/var/run/php-fpm/www.sock;
        include fastcgi_params;
        fastcgi_param  SCRIPT_FILENAME $document_root/yourls-loader.php;
        #uncomment when running via https
        #fastcgi_param HTTPS on;
    }
}

```

IIS
---

If you are using the Internet Information Services from Windows, you can use
this sample `web.config` file:

```xml

<?xml version="1.0"?>
<configuration>
    <system.webServer>
        <rewrite>
            <rules>
                <rule name="YOURLS Engine" stopProcessing="true">
                    <match url="^(.*)$" ignoreCase="false" />
                    <conditions logicalGrouping="MatchAll">
                        <add input="{REQUEST_FILENAME}" matchType="IsFile" ignoreCase="false" negate="true" />
                        <add input="{REQUEST_FILENAME}" matchType="IsDirectory" ignoreCase="false" negate="true" />
                    </conditions>
                    <action type="Rewrite" url="yourls-loader.php" appendQueryString="true" />
                </rule>
            </rules>
        </rewrite>
    </system.webServer>
</configuration>

```

If you have access to the IIS configuration interface, you can dynamically add a rewrite rule. File theses information:

| Row   | Value |
| ----- | ------- |
| Name  | YOURLS |
| Regex | ^(.*)$ |
| Type  | Rewrite |
| Location | ... |

Lighttpd
--------

If you are using lighttpd, use this sample `simple-vhost` as a starting
point:

```lighttpd

server.document-root = "/path/to/app"

url.rewrite-once = (
    # configure some static files
    "^/assets/.+" => "$0",
    "^/favicon\.ico$" => "$0",

    "^(/[^\?]*)(\?.*)?" => "/yourls-loader.php$1$2"
)

```
