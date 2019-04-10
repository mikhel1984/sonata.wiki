In order to do some manipulations with graphs, load module

    import 'graph'

The graph can be defined as a list of nodes/edges. 

    a = Graph {'a','b',           -- nodes
               {'a','c'},         -- edge (default weight is 1)
               {'d','u',w=3},     -- undirected weighted edge
               {'u','v',w12=2},   -- directed weighted edge
               {'v','a', 5, 6}}   -- two directed weighted edges

Parameters of graph.
    
    a['d']['u']                -- weight of edge 'du'
    a:nodes()                  -- list of nodes
    a:edges()                  -- list of edges
    #a                         -- number of nodes

Check some of characteristics.

    a:isDirected()
    a:isWeighted()
    a:isComplete()
    a:isNegative()

Graph can be modified.

    a:add('t')            -- add node
    a:add {'t','w'}       -- add edge
    a:remove ('a')        -- remove node and all connected edges

Search path.

    a:bfs('d','v')        -- breadth first search
    a:dfs('d','v')        -- depth first search
    a:pathD()             -- Dijkstra algorithm
    a:pathBF()            -- Bellman-Ford algorithm