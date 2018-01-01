**LuaCalculus** provides an interface for interaction with **Gnuplot** (at least for **Unix**-like systems). 

    import 'gnuplot'

Image parameters has to be defined as a **Lua** table, while each function is represented in its subtables. 

    a = {xrange={0,10},              -- interval for x, from 0 to 10
         {'2*sin(x)'}}               -- function is represented as a string
    Gnu.plot(a)

You can redefine output to save result into file.

    a = {terminal='jpeg',            -- save to jpg-file
         output='my.jpg',
         {'cos(x/2)'}}

It is possible to build a parametric function

    a = {parametric=true,           -- (== 'set parametric')
         size='square',             -- (== 'set size square')
         xrange={-1,1}, yrange={-1,1},
         {'sin(x)'},{'cos(x)', ls=3}}

or work in polar coordinates

    a = {polar=true,
         grid='polar',               -- (== 'set grid polar')
         samples=400,                -- number of points
         key=false,                  -- don't show the legend (== 'unset key')
         xrange={-math.pi,math.pi}, yrange={-math.pi,math.pi},
         {'3*cos(5*t)'},
         {'2*cos(3*t)', ls=2}}       -- (== 'linestyle 2')

In order to build surface, set appropriate flag.

    a = {surface=true,
         grid=true,                  -- (== 'set grid')
         xrange={-5,5}, yrange={-5,5},
         {'x^2+y^2'}}
        
Only part of **Gnuplot** options are predefined in **LuaCalculus**. You can choose your table with the help of function

    Gnu.isavailable(a)

But you can use explicit **Gnuplot** commands with the help of field _raw_. It should work both for common options and function parameters, with or without other table fields. For example 

    Gnu.plot {raw='plot [-2*pi:2*pi] sin(x)'}

Functions in the previous examples were defined as strings, but it is possible to work with other objects.

    fn1 = function (x) return x^2-2*x end
    tbl = {{1,2},{2,4},{4,7},{7,9}}

    Gnu.plot {
       title = 'Sources',
       xrange = {0,10},
       {fn1, with='lines',title='function'},   -- plot Lua function
       {tbl, lw=3,title='table'},              -- plot Lua table
       {file='my.dat',title='file'}            -- plot data from file 'my.dat'
    }

In order to simplify work with tables, you can use them as objects.

    g = Gnu(a)                       -- save table as 'gnuplot' object
    g:plot()                         -- plot the result
    print(g)                         -- print content
    g2 = g:copy()                    -- make copy of all options
    g2:isavailable()                 -- check the list of options