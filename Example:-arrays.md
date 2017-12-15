In order to work with arrays, add the appropriate module.

    import 'array'

Default alias for this module is _Arr_. You can create an empty array by defining it dimensions. 

    a = Arr {2,3,4}

Note that the argument here is a table. Arrays in **LuaCalculus** are sparse, so this operation doesn't allocate memory for all the elements. In order to set some value, specify its index (also in form of **Lua** table). The numbering starts with 1. Negative index denotes numeration from the 'end'.

    a:set({1,2,1}, 4)

Function 

    a:get{1,2,1}

return the saved value or _nil_ if the cell is empty. Operation

    #a

show the capacity of the array, but not the current number of elements. Copy can be obtained with the help of 

    b = a:copy()

In order to get dimension, call

    b:dim()

The result will be a table. Sizes of two arrays can be compared using 

    a:isequal(b)

Arithmetic operations perform actions element-wise.

    c = a - b
    c = a * b
    c = a^0.5

Arbitrary function for element-wise operations can be applied to an array or couple of arrays with the help of _map_ and _apply_

    a:map(function (x) return 10*x end)
    Arr.apply(a,b, function (x,y) return x*y end)

New array can be obtained from two others using operation of concatenation along the given axes

    d = Arr.concat(a,b,3)

In order to subtract a part of elements, specify the lower and upper bounds

    d = a:sub({1,1,1},{-1,-1,2})

There are at last two possibilities for the array visualisation. The firs one is the function 

    a:fullstring(1,2)

It will print the array as a sequence of 2D slices. In this example each slice will show the elements of the first and second axes in every possible combination of other indexes. Another approach is the using of iterator

    for i,v in a:next() do print(v) end

Variables _i_ and _v_ denotes index and value correspondingly. 