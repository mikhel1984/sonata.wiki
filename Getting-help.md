### Online help
**Sonata** has its own system for documentation of the functions. Use _help(object)_ to see description. Calling it without any arguments will show you all available functions and modules.

    help()

For standard function write its name, for example,

    help(sin)

In order to get the list of functions in some module, like an _array_, call

    help(Arr)

As a result, you will see the list of available functions that was documented, but only if the module was already downloaded. The given list is divided into sections to be more readable. If you want to get information about some function from the module, write its name together with the module name, e.g. for _concat_ 

    help(Arr.concat)

### Offline help
The program folder contains file _help.html_ with function descriptions and examples of application. This file can be generated from source code using commands 

    lua sonata.lua --doc 

or 

    lua sonata.lua -D

If localization is defined (parameter _LC_LOCALIZATION_ is uncommented), help page will be saved with defined language.

### Quick review
Run file _intro.note_ with command 

    lua sonata.lua intro.note

It contains a small review of available functions and modules with the ability of interaction. 

### Program help
Enter 

    lua sonata.lua -h

or 

    lua sonata.lua --help

to see available options for **Sonata** and some additional information.