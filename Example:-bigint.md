**Sonata** has the possibility to work with arbitrary precision integers with the help of the appropriate module.

    import 'bigint'

There are two possible constructors for big integers, based on numbers and strings. The second variant could be useful in case when the number is too big for the standard **Lua** representation.

    a = Big(123)           -- use number
    b = Big('456')         -- use string
    c = a:copy()           -- get copy of the big integer

In order to get the value of a big integer, use an appropriate method. The result depends on the length of the number.

    a:val()

Number of digits can be found using the 'get length' method

    #a

You can use standard arithmetical operations.

    a + b
    a - b
    a * b
    a / b   -- integer division
    a % b   -- the remainder of division
    a ^ b

Comparisons are also available.

    a == b
    a > b
    etc.

But in order to check equality between big integer and standard **Lua** number, use function

    a:eq(123)

because for comparison with numbers default **Lua** mechanisms are used. There are also some specific implementations of typical functions like

    a:fact()
    b:abs() 

The long number can be represented in a more human readable form with the help of function

    a:str()

**P.S.** Remember that calculations with big integers work slower than with standard numbers.