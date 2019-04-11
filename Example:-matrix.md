Matrices are a powerful tool in many areas of science and technology. Many matrix operations are implemented in **Sonata** too. The load operation is typical. 

    import 'matrix'

The numbering of elements starts from 1. Matrices are sparse by default.

The constructor accepts elements as a table with a matrix row. 

    a = Mat {{1,2},{3,4}}
    b = a:copy()

Vector can be obtained both in explicit form and using special function, which accepts table 

    c = Mat.V {1,2,3}        -- Mat {{1},{2},{3}}

Number of elements can be found using function

    c:size()                -- return number of rows and columns 

You can use standard **Lua** notation in order to get and set values. But in this case there is no index checking.

    tmp = a[2][1]           -- 3
    a[2][1] = 10

Special getters are defined for interaction with matrix objects. They are more slow, but also more flexible. 

    a:get(1,2)              -- get element from row = 1, column = 2
    a:get(2,-1)             -- get element from row = 2, column = 2
    a({},1}                 -- get first column, a(...) is the same as a:get(...)
    a(2,{2,1,-1})           -- inverted second row

Some additional matrix generators.

    Mat.eye(2)              -- return identity matrix 2x2
    Mat.zeros(2,1)          -- return matrix 2x1 with zero elements
    Mat.ones(4)             -- return matrix 4x4 with ones
    Mat.ones(2,3,42)        -- return matrix 2x3 where each element is 42
    Mat.rand(4,3)           -- matrix 4x3 with random values between 0 and 1
    Mat.fill(2,2,function(r,c) return r*c end) -- generate matrix 2x2 using given function 
    Mat.diag({4,5,6})       -- return matrix with given elements on the main diagonal

Matrix specific operations.

    a:T()                  -- return transpose of the matrix
    a:inv()                -- return inversion of the square matrix
    a:det()                -- find determinant of the square matrix
    a:pinv()               -- return pseudo inverse of the given matrix
    a:lu()                 -- LU decomposition
    a:chol()           -- Cholesky decomposition
    a:rref(Mat.V {5,6})     -- perform Gauss transformation to solve the equation
    a:diag()               -- return elements of the main diagonal

Arithmetic operations. 

    a + b
    a - b
    a * b
    a / b      -- a * b:inv()
    a ^ 3
    a ^ -1     -- a:inv()
    -- vector operations
    c:cross(Mat.V{3,4,5})    -- cross product
    c:dot(Mat.V{3,4,5})      -- scalar product

There are some methods that allows to apply given function to all elements of a matrix.

    a:map(function (x) return x^2 end)       -- return new matrix with squares of the elements
    a:map(function (x,r,c) return x*r*c end) -- functions depends not only on the value, but also on the indexes
    Mat.apply(function (x,y) return x+y end, a, b) -- get sum of all elements

In is also possible to concatenate matrices.

    a .. b    -- horizontal concatenation
    a // b    -- vertical concatenation
