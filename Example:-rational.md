A rational number can be represented as a ratio of two integers. So, all the results of manipulations also should be representable in such way. 

    import 'rational'

Creation of new numbers.

    a = Rat(1,2)            -- 1/2
    b = Rat(2)              -- 2/1

In order to get decimal representation, call

    a:val()

Numerator and denominator could be obtained with the help of the following functions.

    a:Nu()                  -- numerator
    a:De()                  -- denominator 

Arithmetic operations

    a + b
    a - b
    a * b
    a / b
    a ^ 4

The comparison also works.

    a > b
    a ~= b
    a <= a

Auxiliary method.

    Rat.gcd(125,65)           -- greatest common division    