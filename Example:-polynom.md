This module allows you to perform operations with polynomials. 

    import 'polynom' 

First of all, you should define polynomial object

    a = Poly(1,2,3,4)       -- x^3+2*x^2+3*x+4
    b = Poly(1,1)           -- x+1
    c = a:copy()
    d = Poly.coeff{-1,1,0}  -- when the roots are known: x(x-1)(x+1)

In order to get polynomial value in some point _x_, call 

    a:val(1)
    a(1)                    -- the same as a:val(1)

Order of the polynomial

    #a

Some arithmetic operations are available.

    a + b
    a - b
    a * b
    a / b                   -- whole part of the division  
    a % b                   -- remainder of the division 
    b ^ 3

Integration and differentiation. 

    b:int()                  -- argument can be used to define the free ratio, default is 0
    a:der(2)                 -- return new polynomial and its value for x=2 (optional)

Comparison.

    a == c
    a > b                    -- true if the first polynomial has higher order then the second one

Real roots can be found using the following function.

    a:real()                 -- get table of real roots

Polynomial can be presented also in human-friendly form.

    a:equation('s')          -- use variable 's' in string
