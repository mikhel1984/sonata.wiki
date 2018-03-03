This module contains functions for numerical solution of different mathematical problems, like search of the equation roots of integration.

    import 'numeric'

Parameter _Num.TOL_ contains the accuracy of solution that functions try to achieve. Default value is 0.001. Most methods require **Lua** function as the first argument.

Root of equation _f(x)=0_ (in current example _sin(x)=0_) can be found using the following functions. The first approach requires interval for the root localization, while the second just needs in initial approximation. 

    Num.solve(math.sin, math.pi*0.5, math.pi*1.5)   -- method of chords
    Num.newton(math.sin, math.pi*0.7)               -- Newton's method

For the numeric approximation of derivative and integral use, correspondingly

    Num.diff(math.sin, 0)
    Num.trapez(math.sin, 0, math.pi)

Runge-Kutta method (ode45) is implemented for solving the differential equations in form _f(x,y)=0_. 

    Num.ode(function (x,y) return x*y end, 
            0, 1, 3)                                -- find solution for x = [0,3], where y(0) = 1

The method returns table of intermediate points (x,y) and value of the function y(x) in the last point. Higher order ODE can be solved with the help of matrix representation. For example, for equation y''-2y'+2' = 1 we can introduce variables x1 = y, x2 = y', then x1' = x2 and x2' = 1+2*x2-2*x1.

    myode = function (t,x) return Mat.V {x(2), 1+2*x(2)-2*x(1)} end
    y, x  = Num.ode(myode, 0, Mat.V {3,2}, 2, 0.2)  