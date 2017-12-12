When you run **LuaCalculus**, it has some common functions for "everyday use". Some of them are just aliases for standard **Lua** functions (like _sin_ for _math.sin_), others are defined to expand the standard library (for example, _round_). All of them are contained in the automatically loaded module _main.lua_. 

In order to load additional module, such as _array_, use function 

    import 'array'

You still can use standard **Lua** function _require_ ("require 'liblc.array'"), but in **LuaCalculus** _import_ has some benefits. First of all, it not only load the module, but also integrate its descriptions of the functions into the common help system and defines short aliases. So, you can call 

    help(Arr)

to get list of module functions. Secondly, you can load some modules simultaneously, just write their names divided by space 

    import 'array' 'bigint' 'matrix'

In order to load all the modules, enter 

    import 'all'

Finally, if you want to get current status of the modules, call

    help(import) 