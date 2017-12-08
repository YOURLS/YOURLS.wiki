Nginx full support is an on-going and community driven effort. The server configuration can differ from one install to another, depending on your needs (and if you elect to run nginx you're supposed to be able to adapt the configuration based on these needs)

```nginx
server {

  # Listen IPv4 & v6
  listen 80;
  listen [::]:80;

  # Optional SSL stuff
  # Must be edited
  listen              443              ssl;
  listen              [::]:443         ssl;
  ssl_certificate     example.com.crt;
  ssl_certificate_key example.com.key;
  
  # Server names
  # Must be edited
  server_name example.com www.example.com;

  # Root directory
  # Must be edited
  root /path/to/files;

  # Rewrites
  location / {
    # Try static files, then yourls-loader.php
    try_files $uri $uri/ /yourls-loader.php?$args;
  }
  
  # PHP engine
  location ~ \.php$ {
	include fastcgi.conf;
	include fastcgi_params;
    
  	# May be edited
    fastcgi_pass unix:/var/run/php5-fpm.sock;
  }

}
```

If you experience problems with this config, or have any improvement or alternative to suggest, please [join this discussion](https://github.com/YOURLS/YOURLS/issues/1715)

