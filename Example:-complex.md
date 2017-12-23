In order to work with complex numbers, load the appropriate module.

    import 'complex'

Function _import()_ add also complex unit "_i" and redefine function _sqrt()_ to work with negative values. Complex number can be obtained using constructor or from arithmetic equation

    a = Cmp(1,2)       -- 1+2j
    b = Cmp(3)         -- 3+0j
    c = 4+_i*5  

Following functions are specific for the complex numbers

    a:Re()             -- real part   
    a:Im()             -- imaginary part
    a:conj()           -- conjugated value
    a:abs()            -- absolute value (module) of a complex number
    a:arg()            -- argument (angle) of a complex number

All basic arithmetic operations are available

    a + b
    a - c
    a * c
    a / b
    a ^ c

Comparison for complex numbers is not defined, but it is possible to check equality and inequality. 

    a == b
    a ~= c