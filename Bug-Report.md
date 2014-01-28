You want to submit a bug report? Neat! Good bug reports help make YOURLS better. Please <font color="AA0000">read and follow these **rules**</font> before you proceed.

## Security issues

Security issues are a special case. If you find a security hole in YOURLS, disclosing it to the public with opening an issue is not the ideal.

Make 100% sure it is a security hole (same process as bug reports -- read below) but instead of opening an issue, send an email to Ozh, `ozh at ozh dot org`.

## Rules for bug reports

1. **Make sure it is a bug**.  
   YOURLS has been installed by a few thousands people before you, so if
   you're about to report something very trivial that would have been noticed for long, maybe it's
   not a bug, but only a problem on your side (YOURLS config, server config, or a good old
   _PEBKAC_ case...)
2. **Use the GitHub issue search**.  
   Check if the issue has already been reported. Reporting duplicates is a waste of
   time for everyone. [Search](https://github.com/YOURLS/YOURLS/search?type=Issues) in **all issues**, open and closed.
3. **Check if the issue has been fixed**.  
   Try to reproduce it using the latest [master](https://github.com/YOURLS/YOURLS/archive/master.zip).
   Maybe it has been fixed since the last stable release.
4. **Give details**.  
   Give any information that is relevant to the bug: 
   * YOURLS & MySQL & PHP versions
   * Server Software
   * Browser name & version
   
   What is the expected output? What do you see instead? See the report example below.  
6. **Be accurate**.  
   Vague statements ( _"it makes an error"_ ) are useless and will probably get
   your issue closed without particular kindness. A good bug report must not leave others needing
   to chase you up for more information.
7. **Isolate the problem**.  
   Isolate the problem as much as you can, reduce to the bare minimum required to reproduce the issue.
   Don't describe a general situation that doesn't work as expected and just count on us to pin
   point the problem. 
8. **Use understandable English**.  
   This project gathers people from all over the world, and that
   is awesome. We know that not everyone writes and read English fluently, but that is the only
   way to have all these people collaborate. If you're not comfortable with writing English, please
   get help from a friend and avoid automatic translators. Aim for clear short sentences with
   punctuation, no abbreviations.
   
Not complying to these rules will get your issue closed with harsh comments :)

Feeling ready? Then [open a new issue](https://github.com/YOURLS/YOURLS/issues/new?title=Issue+title+--+be+DESCRIPTIVE&body=Before%20any%20bug%20report%2C%20check%20you%20are%20using%20the%20LATEST%20release%20or%20the%20development%20branch.%20Make%20sure%20you%20have%20SEARCHED%20closed%20issues%20first.%20Read%20the%20GUIDELINES%20linked%20in%20the%20yellow%20notice%20box%20above.%20Now%20please%20DELETE%20these%20first%20lines.%0A%0A%0A%23%23%23%20Reproducible%20Bug%20Summary%20%0A%0A1.%20This%20is%20the%20first%20step%0A2.%20second%20step%0A3.%20etc...%0A%0AThis%20is%20a%20bug%20because...%0A%0A%0A%23%23%23%20Technical%20details%0A%0A*%20YOURLS%20version%3A%0A*%20PHP%20version%3A%0A*%20Any%20other%20useful%20information%20depending%20on%20context%20%28server%20version%2C%20mysql%20version%2C%20browser%20version%2C%20OS%20version...%29%0A)

## Sample Bug Report

> Short and descriptive bug report title -- helpful for others to search
>
> A detailed description of the issue.  
> What is the expected output? What do you see instead?
>
> What steps will reproduce the problem?  
> 1.  
> 2.  
> 3.  
>
> Any other information relevant to the issue: YOURLS version, web server,
> PHP, OS, browser if applicable, etc...