Installing and updating YOURLS from `git` is handy and quick. You will of course need basic [git knowledge](https://guides.github.com/introduction/git-handbook/)

## Installation

1. Get a command prompt in a directory   
2. Clone the repository with `git clone https://github.com/YOURLS/YOURLS.git`. This will create a YOURLS directory with all YOURLS files.

Done!

## Update

### Manual

To get the latest official changes, you may:  
1. Get a command prompt in your YOURLS directory   
2. Type `pull` command:  
```bash
git pull https://github.com/YOURLS/YOURLS.git master
```

Done!

### Automatic

You can use [Cron Job](http://wikipedia.org/wiki/Cron) to frequently fetch last patches and commits in your local repository:  
```bash
0 0 */2 * * cd /path/to/yourls && git pull -q https://github.com/YOURLS/YOURLS.git master
```  
*This command will fetch diffs every two days. Note the Cron functionality depends of your hosting.*
