This module contains some common data structures.

    import 'struct'

There are foolowing objects are available.

Stack. 

    a = DS.Stack()
    a:push(1)
    a:push(2)
    a:size()         -- number of elements
    a:top()          -- = 2
    a:pop()          -- return 2 and remove it

Queue.

    b = DS.Queue()
    b:push(1)
    b:push(2)
    b:top()           -- = 1
    b:pop()           -- return 1 and remove it

Heap.

    c = DS.Heap()
    c:push(1)
    c:push(2)
    c:top()           -- maximal element, i.e. 2
    c:pop()           -- return maximal element, remove it

Set.

    d = Set {1,2,3,4,1}
    e = Set {2,4,6}
    d + e             -- union
    d * e             -- intersection
    f = d:map(sin)    -- apply sine to all elements of the set
    d:list()          -- table with elements of set
    