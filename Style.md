*** **draft -- this relates to a future version of YOURLS** ***

YOURLS design is now built on top of [Bootstrap](http://getbootstrap.com/), a popular
web development framework.

As such, YOURLS utilizes [LESS CSS](http://lesscss.org/), a dynamic stylesheet language.

## Theme
If you want to modify YOURLS style for your own good and create a new theme see [[Themes]] wiki page.

## How to?
**Don't edit `/assets/css` files!**  
If you want to modify YOURLS style for your own good or to submit a fix, edit `/assets/less/yourls.less` and
recompile this file to `../css/yourls.min.css`. Remember to also minify the resulting CSS file.  
Other `.less` files should be left unmodified, as they all come as is from different dependencies.