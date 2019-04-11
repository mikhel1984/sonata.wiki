The module contains some functions for the statistical analysis of the data.

    import 'stat'

Data should be represented as a **Lua** table. Weights are also could be defined.

    X = {3,2,5,6,3,4,3,1}     -- data
    w = {1,1,0,1,2,2,1,1}     -- weights

Typical characteristics. 

    Stat.max(X)               -- maximum value and index
    Stat.median(X)            -- median of the set
    Stat.freq(X)              -- table of frequencies 
    Stat.sum(X,w)             -- sum of values

Most functions in this module can work with and without weights. 

    Stat.mean(X,w)            -- mean value
    Stat.geomean(X)           -- geometric mean
    Stat.harmean(X,w)         -- harmonic mean

    Stat.std(X,w)             -- standard deviation and variance
    
    Stat.moment(3,X,w)        -- non-central moment 

Parameters of distribution are also available here.

    Stat.tpdf(2, 3.3)         -- probability density function for Student distribution
    Stat.poisscdf(3, 0.5)     -- cumulative density function for Poisson distribution

    