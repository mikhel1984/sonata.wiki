**LuaCalculus** has its own system for documentation of the functions. Use _help(object)_ to see description. Calling it without any arguments will show you all available functions and modules.

    help()

For standard function write its name, for example

    help(sin)

In order to get the list of functions in some module, like _array_, call

    help(Arr)

As a result, you will see the list of available functions that was documented, but only if the module was already downloaded. The given list is divided into sections to be more readable. If you want to get information about some function from the module, write its name together the module name, e.g. for _concat_ 

    help(Arr.concat)

Every module has list of operations for testing its functionality. This list can be used as an example of the module usage. It can be opened from the interpreter with the help of function

    example('array')

where argument is a module name. The function works even if the module was not loaded.