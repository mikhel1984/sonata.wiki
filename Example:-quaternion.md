The module provides some functions for working with quaternions.

    import 'quaternion'

The object can be created using two construction:

    a = Quat {1,2,3,4}    -- list of coefficients w-x-y-z
    b = Quat {w=3, x=4}   -- explicit declaration

In both cases, omitted coefficients will be equal to zero. 

Basic operations are:

    a:conj()   -- conjugation 
    a:inv()    -- inversion, the same as a^(-1)
    a:abs()    -- norm, i.e. sqrt(w*w+x*x+y*y+z*z) 

Available arithmetic operations:

    a + b
    a - b
    - a
    a * b
    a ^ k  -- in general k is either positive integer or -1, if |a| == 1 then k can be arbitrary

Division is not defined, use multiplication to inverted quaternion instead it. Equality between two values also can be checked.

Quaternion can be transformed into unit with the help of function _normalize_ which works in-place. Such objects can be used for operations with rotation.

    a:normalize()    -- transform 'a' into unit form
    m = a:toRot()    -- return equal rotation matrix 3x3
    a:toAA()         -- return angle and axis of rotation
    a:rotate({4,5,6}) -- apply rotation to the vector and return result
    Quat.slerp(a,b,0.3) -- spherical linear interpolation

Quaternion can also be created based on parameters of rotation.

    c = Quat.fromAA(0.5, {1,2,1})  -- set angle and axis of rotation 
    d = Quat.fromRot(m)            -- set rotation matrix 
