Rational number can be represented as ratio of two integers. So, all the results of manipulations also should be representable in such way. 

    import 'rational'

Creation of new numbers.

    a = Rat(1,2)            -- 1/2
    b = Rat(2)              -- 2/1

In order to get decimal representation, call

    a:decimal()

Numerator and denominator could be obtained with the help of the following functions.

    a:Nu()                  -- numerator
    a:De()                  -- denominator 

Arithmetic operations

    a + b
    a - b
    a * b
    a / b
    a ^ 4

Comparison also works.

    a > b
    a ~= b
    a <= a

Module also contains couple of functions for integer numbers.

    Rat.gcd(125,65)           -- greatest common division
    Rat.prime(100)            -- list of prime numbers from 1 to 100