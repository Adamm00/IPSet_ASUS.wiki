This is the official Wiki/documentation for Skynet, a firewall addition designed for Asus routers.

>Note: _As with any Wiki, this documentation is a constant work-in-progress.  Most of the content is contributed by the community - anyone with a Github account can edit it._

## Common Issues

### Lock File Detected

This warning should generally disappear within 60 seconds. Skynet has a built in lockfile system to prevent certain functions and commands interfering with each-other and causing race conditions.

<br><br>

### Application.exe or Website.com Is Blocked

Don't worry, tracking down false positive bans was at the core of design. Generally speaking you can follow these steps to find (and unban) anything incorrectly on your Blacklist!

1. Enable Debug Mode via the installer;

`sh /jffs/scripts/firewall install`

<br>

2. Open the blocked application/website and use the command;

`sh /jffs/scripts/firewall debug watch`

<br>

3. Now look for a flood of [BLOCKED - OUTBOUND] coming from the same IP. This most likely will be the IP you are looking for if its being spammed in large numbers.

<br>

4. Copy the IP following "DST="  it should look something like this;

`DST=175.115.37.52`

<br>

5. Double check the IP is not actually something that should be banned, use a search tool like alienvault.

`https://otx.alienvault.com/indicator/ip/175.115.37.52/`

<br>

6. Great we have confirmed we found the IP of the blocked website/application we are looking for, lets whitelist it!

`sh /jffs/scripts/firewall whitelist ip 175.115.37.52`

<br><br>

### AB-Solution Plus Content Failed

In recent versions AB-Solution and Skynet have been working together for better integration. Skynet now offloads some malware website blocking to AB-Solution to prevent false positives from sites based on shared hosting where IP based blocking may cause false positives.

To remove this error and enable "Plus Content", under the "b" option in AB-Solution select the option "Use additional hosts files"
