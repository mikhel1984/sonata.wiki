There is a set of predefined parameters which can be useful for calculations.

    import 'const'

After the loading these constants are available with the help of alias "_C". For conveniance, numbers are grouped into tables: phy - physics, astro - astronomy, math - mathematics. 

    _C.phy.c        -- speed of light
    _C.phy.c_u      -- string with units

Constants are "immutable", so the equation 

    _C.phy.c = 0

will result in error. You can define your own constants with the help of special functions.

    _C.add('foo',42)   -- create constant 'foo'
    _C.foo             -- 42
    _C.remove('foo')   -- delete constant 'foo', for example, to re-define its value
