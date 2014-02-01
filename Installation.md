### Compilation

Compilation is straightforward on unix-based systems. To compile, Augmented Types requires a reasonably up-to-date version of GCC (gcc v4.2 worked fine for me), flex, bison, and PHP >= 5.4. 
Note that on ubuntu, the `phpize` utility isn't included by default. To install it, you need to install the `php5-dev` package via apt-get.

Once all the dependencies are satisfied, Augmented Types can be compiled via the following commands:

    phpize
    ./configure --enable-augmented_types
    make
    make test

### Installation

Installation is slightly trickier than compilation, because it requires both the compiled shared library to be installed and including a line of configuration to instruct PHP to load the shared library upon startup. Installing the shared library simply requires you to run:

    sudo make install

Loading the shared library upon startup requires that you insert the following directive in your php configuration file of choice:

    zend_extension=/path/to/php/modules/directory/augmented_types.so

Your system's `/path/to/php/modules/directory/` can be found by issuing `php -i | grep extension_dir`, and your system's main PHP configuration file can be found by issuing `php -i | grep 'Loaded Configuration File'`.

To ensure that Augmented Types is properly installed, you should see augmented\_types in the output of `php -v`

### Enabling it

To turn it on permanently on your local machine, add this section to your main config file:
```ini
[Augmented Types]
augmented_types.enforce_by_default = 1
```

Or alternatively, you can turn it on by using the ```ini_set```  function from your PHP script:
```php
<?php
ini_set("augmented_types.enforce_by_default",1);
```



### Making it work with Opcode Cachers

Augmented Types should work with all major opcode cachers, so long as the Augmented Types module is loaded _before_ the opcode cacher module. This is because Augmented Types encodes all of a given function's type information in the compiled representation of the function, which is also cached by opcode cachers. If Augmented Types is loaded before your opcode cacher, functions' type information will also be cached by your opcode cacher. If it loaded after, all type enforcement information will be lost by your opcode cacher.

The order in which dynamic extensions are loaded is given by the output of `php -v`. As long as Augmented Types is above your opcode cacher, you should be good. The order in which dynamically-loaded extensions are loaded is determined completely by the order in which your .ini configuration files are loaded. Ini files are loaded top-to-bottom beginning with the main config file (found by `php -i | grep 'Loaded Configuration File'`). Thus, if you were to put the line `zend_extension=/path/to/augmented_types.so` in the first line of your main config file, Augmented Types would be loaded first.

If your opcode cacher is compiled statically into your build of PHP (which could be the case in PHP 5.5), you will have to recompile PHP with the OpCache disabled or loaded as a shared object, and then load it after Augmented Types.
