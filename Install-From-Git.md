# How to install YOURLS with Git

Global Knowledge
----------------
* [Learn Git](http://try.github.io)
* [Git Docs](http://git-scm.com/doc)

Installation
------------
1. Get a command prompt in a directory   
2. Clone the repository `git clone https://github.com/YOURLS/YOURLS.git`, and checkout the tagged release you'd like to use.  
	This will create a YOURLS directory with all YOURLS files.
3. It's done!

Update
------

### Manual

To get the latest official changes, you may:
1. Get a command prompt in your YOURLS directory   
2. Type `pull` command:  
	```bash
	git pull https://github.com/YOURLS/YOURLS.git master
	```
3. It's done!

### Automatic

You can use [Cron Job](http://wikipedia.org/wiki/Cron) to frequently fetch last patchs and commits in your local repository:  
```bash
0 0 */2 * * cd /path/to/yourls && git pull -q https://github.com/YOURLS/YOURLS.git master
```  
*This command will fetch diffs every two days. Note the Cron functionality depends of your hosting.*
