Augmented Types has the facilities for both whitelisting and blacklisting specific files and directories. Being in the whitelist means that a file (or all files in a directory) will be compiled and enforced by augmented types, and membership in the blacklist means the opposite. Note that, by default, if a file or directory is _not_ included in either list, that file (or all files in that directory) will _not_ be compiled. This behavior can be reversed by setting the ini directive `augmented_types.enforce_by_default=1`.

As of v0.6.6, the whitelist and blacklist can be set via two ini settings `augmented_types.whitelist` and `augmented_types.blacklist`. Both ini settings take a list of paths separated by the `:` character. For example, I could whitelist `/var/www` and `/a/b/c` via the setting `augmented_types.whitelist=/var/www:/a/b/c`.

You can also whitelist and blacklist paths by calling the whitelist and blacklist functions in the PHP codeblock below. Note that this method of white/blacklisting is dependent on runtime include order to function correctly. For example, if I whitelist '/var/www/index.php' via the whitelist function but that file has already been included in the flow of execution, augmented types will _not_ go back and compile (or enforce) the function annotations in that file. Ini settings, on the other hand, are always loaded before any PHP code is compiled and executed, thus you will not run into this problem if you blacklist/whitelist paths via ini directives.

The whitelist and blacklist functions are as follows: 
```php
<?php

/**
* This function whitelists an array of directories and files. The paths
* contained in $paths can be either relative or absolute, as long as they
* point to valid directories or files. This function returns an integer
* indicating how many valid paths were added to the whitelist. For example,
* this would be a valid $paths array: ['.', getcwd()]
*
* @param string[] $paths - The array of paths to add to the whitelist
* @return int - the number of valid paths added to the whitelist
*/
function augmented_types_whitelist(array $paths) {}

/**
* This function blacklists an array of directories and files. The paths
* contained in $paths can be either relative or absolute, as long as they
* point to valid directories or files. This function returns an integer
* indicating how many valid paths were added to the blacklist. For example,
* this would be a valid $paths array: ['.', getcwd()]
*
* @param string[] $paths - The array of paths to add to the blacklist
* @return int - the number of valid paths added to the blacklist
*/
function augmented_types_blacklist(array $paths) {}
```
 
As you can see, both functions return the number of valid paths added to their respective lists, so a good way to call either of these functions would be wrapped in an assertion that count($paths) === augmented_types_xxxxxlist($paths).

## Priority of whitelists and blacklists
One useful feature of whitelisting and blacklisting in augmented_types is that matching a file to a list uses longest prefix matching. This is best explained with an example. Say you include the paths '/a/b' and '/var/www' in the blacklist and you include the path '/a/b/c' in the whitelist. The file '/a/b/c/index.php' will then be found to be whitelisted (and thus compiled and enforced by AT), since its longest prefix match is '/a/b/c', which is in the whitelist. The file '/var/www/index.php' will be blacklisted and ignored by augmented types. Note that augmented types expands all relative paths to absolute paths when they are added to either list. Also, in the event of a tie for longest prefix, the blacklist will win by default. (This setting is configurable via the ini directive `augmented_types.enforce_by_default`).