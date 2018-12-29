In order to work with complex numbers, load the appropriate module.

    import 'complex'

Function _import()_ add also complex unit "_i" and redefine "standard" functions like _sqrt()_ or _log()_ to work with negative and complex values. Complex number can be obtained using constructor or from arithmetic equation

    a = Comp(1,2)       -- 1+2j
    b = Comp(3)         -- 0+3j
    c = 4+_i*5  
    d = Comp.trig(2,0)  -- 2+0j

Following functions are specific for the complex numbers

    a:real()           -- real part   
    a:imag()           -- imaginary part
    a:conj()           -- conjugated value
    a:abs()            -- absolute value (module) of a complex number
    a:angle()          -- argument (angle) of a complex number

All basic arithmetic operations are available

    a + b
    a - c
    a * c
    a / b
    a ^ c

Comparison for complex numbers is not defined, but it is possible to check equality and inequality. 

    a == b
    a ~= c