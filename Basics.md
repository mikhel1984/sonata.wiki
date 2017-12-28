**LuaCalculus** works in standard **Lua** interpreter. It redefines names of the basic mathematical functions to simplify their usage. It also introduces some additional methods, that are not a part of the standard library, and perform localization. Call the program using 

    lua -i calc.lua

In **Unix** you also can make the file executable. 

Since **LuaCalculus** is not a standalone program, follow **Lua** rules and syntax when you work with it. 

    a,b = 3, 4
    c = sqrt(a^2+b^2)
    sin(_pi/4)

Note that the names of the constants (_pi,_e etc.) start from underscore. Additional functionality can be achieved with the help of special modules. Call

    help()

in order to get the information about available functions.

    There are some additional functions, that could be useful, for example, for debugging. 

    lctype(obj)           -- return type of the standard or LuaCalculus object
    flip(tbl)             -- print the table content, for long lists it asks about continuation

If you have a script, call it with the help of standard function

    dofile 'script_name'

Another way to execute it is to write name (or names) of the file in program arguments. In this case program will be closed after execution of the last file.

    lua calc.lua 'file1' 'file2' etc. 
    