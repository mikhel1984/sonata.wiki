**Sonata LC** is a **Lua** based program for mathematical calculations. It can be used in several ways. 

### Interactive mode
You can interact with **Sonata** in **Matlab**-like style. There are two ways to call the program, each has its preferences and drawbacks. Default call uses an interpreter, defined in **Sonata**:

    lua sonata.lua

_Pros_
* the same input format for all **Lua** 5.* versions
* ability to write log of the session
* a result of the last operation is in variable _ans
* in case of text coloring errors are red

_Cons_ 
* errors of interpretation are possible
* takes a little more time
* history (button "arrow up" doesn't work)

The second approach uses standard **Lua** interpreter.

    lua -i sonata.lua

_Pros_
* stable
* fast
* history works

_Cons_
* log and variable _ans don't work
* in **Lua** 5.1 and 5.2 start your call from "=" sign

You can perform different arithmetical operations as in other mathematical programs but follow **Lua** rules and syntax. 

    a,b = 3, 4
    c = sqrt(a^2+b^2)
    sin(_pi/4)

Note that the names of the constants (_pi,_e, etc.) start from underscore. Common functions like _sin_ can be called without prefixes. Some useful methods are defined in module _lc_ which is loaded when you call the program. For example, use  

    lc.show(tbl)

to get contents of the object _tbl_. Additional functionality can be achieved with the help of special modules. Call

    help()

in order to get the information about available functions, and 

    help(import)

to show the list of modules.

    There are some additional functions, that could be useful, for example, for debugging. 

    lctype(obj)           -- return type of the standard or **Sonata** object
    flip(tbl)             -- print the table content, for long lists it asks about continuation

If you have a script, call it with the help of standard function

    dofile 'script_name'

or its synonym

    run 'script_name'

### File execution
Another way to execute your scripts is to write file name (or names) in program arguments. In this case, the program will be closed after execution of the last file.

    lua sonata.lua 'file1' 'file2' etc. 

**Sonata** has a special type of files with extension _.note_. 

    lua sonata.lua your_file.note

In fact, it is simple **Lua** commands, which are executed line by line. All comments will be shown, as well as results of expressions. In the case of string 

    -- PAUSE

execution will be paused. Print _Enter_ to continue it or write some expression for execution, for example, you can check the value of a variable or execute any function.
    