Almost every module of **Sonata** has a set of commands for its testing. If you want to check the correctness of the program, call 

    lua sonata.lua -t
    -- or --
    lua sonata.lua --test

or, to check, for example, _matrix_ module

    lua sonata.lua -t matrix

The result will be saved to the file _test.log_ and printed to the terminal. It contains short title, status of the test and execution time in milliseconds. In the footer you can find summary, such as the number of succeed and failed attempts, average time for the module and final status. 