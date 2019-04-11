This module contains functions for the numerical solution of different mathematical problems, like the search of the equation roots of integration.

    import 'numeric'

Parameter _Num.TOL_ contains the accuracy of solution that functions try to achieve. The default value is 0.001. Most methods require **Lua** function as the first argument.

Root of equation _f(x)=0_ (in current example _sin(x)=0_) can be found using the following functions. The first approach requires interval for the root localization, while the second just needs an initial approximation. 

    Num.solve(math.sin, math.pi*0.5, math.pi*1.5)   -- method of chords
    Num.Newton(math.sin, math.pi*0.7)               -- Newton's method

For the numeric approximation of derivative and integral use, correspondingly

    Num.der(math.sin, 0)
    Num.trapez(math.sin, 0, math.pi)

Runge-Kutta method (ode45) is implemented for solving the differential equations in form _f(x,y)=0_. 

    Num.ode45(function (t,y) return t*y end, 
              {0,3}, 1)                               -- find solution for t = [0,3], where y(0) = 1

The method returns table of intermediate points (t,y) and value of the function y(t) in the last point. Fourth (optional) argument can define table with brake condition ({exit = function (time, curr_val, prev_val)...}) and/or step of evaluation ({dt = 1E-6}). Higher order ODE can be solved with the help of matrix representation. For example, for equation y''-2y'+2' = 1 we can introduce variables x1 = y, x2 = y', then x1' = x2 and x2' = 1+2*x2-2*x1.

    myOde = function (t,x) return Mat.V {x(2), 1+2*x(2)-2*x(1)} end
    y, x  = Num.ode45(myOde,    -- functon with vector result
                      {0,2},    -- time interval
                Mat.V {3,2},    -- initial conditions
                   {dt=0.2})    -- time step