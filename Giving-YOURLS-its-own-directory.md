How to have YOURLS running from `http://sho.rt/` but with all files installed in `http://sho.rt/yourls`

## Default install

By default YOURLS installs its files in the directory it will run from (most of the time, the domain root directory, but you can also [install YOURLS in a subdirectory](https://github.com/YOURLS/YOURLS/wiki/.htaccess#case-yourls-installed-in-subdirectory))

It is possible to move all YOURLS files in their own directory, but still having YOURLS served from the parent directory and without changing your URLs

## 1. Move files

Simply create a directory, eg `yourls_subdir/` and move **everything** in this directory 

## 2. `.htaccess`

In the now empty directory, create a `.htaccess` file with the following (replace `sho.rt` and `yourls_subdir` with your hostname and directory name)

```htaccess
<IfModule mod_rewrite.c>
RewriteEngine on
RewriteCond %{HTTP_HOST} sho.rt$
RewriteCond %{REQUEST_URI} !^/yourls_subdir/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /yourls_subdir/$1
RewriteCond %{HTTP_HOST} sho.rt$
RewriteRule ^(/)?$ yourls_subdir/yourls-loader.php [L] 
</IfModule>
```

### Limitations

This doesn't change the fact that YOURLS needs its own `.htaccess` in the directory.