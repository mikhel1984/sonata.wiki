In fact, this module is implementation of logic described by _Roberto Ierusalimschy_ in book "_Programming in Lua_". 

    import 'set'

Elements of the set could be represented as the **Lua** table.

    a = Set {1,2,3,1,4}
    b = Set {3,4,5} 

Operations with single set.

    b:insert(6)         -- add element
    b:check(6)          -- check if the element in the set or not
    b:remove(6)         -- remove element
    #b                  -- number of elements in the set
    b:table()           -- return elements of the set as the Lua table

Operations with couple of sets. 

    a + b               -- union
    a * b               -- intersection
    a / b               -- difference
    a == b              -- check equality of two sets
    a < b               -- true if a is subset of b