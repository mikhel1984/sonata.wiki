**Sonata** provides a special type of files which allows working in a more interactive way. Such files have extension _.note_ or _.notes_. In fact, it is **Lua** script, but syntax corresponds to live interaction with interpretation. In case of _note_-files line comments are printed as is, equations are evaluated and if they return some result, it will be printed too. There are two special types of line comments:
* "_-- [tab] Some text_" is a title, in case of coloring it will be bold
* "_-- PAUSE_" break the execution and switch program to interactive mode, after that you either can push _Enter_ button to continue script execution, or print any command

For example, you have following _note_-file

    --    Test
    a = 1
    b = 2
    -- get result
    a + b
    -- PAUSE

The first line is a title, second and third will be executed (and shown) but without any result, the fourth line will be printed as is, then you will see the result of sum operation, and at the _PAUSE_ line, the program will be switched into interactive mode.