**Sonata LC** is a **Lua** based program for mathematical computations. It is also a library of objects and functions for solving the different mathematical tasks. Each module is independent from others and can be used standalone. 

The project follows the principles:
* Simple console-based tool for mathematical calculations.
* Portability because the program is written in pure **Lua** without external libraries.
* As intuitive as possible interface. Most functions have **Matlab**-like names. 
* Ability to customize program by extension or localization. 
* **Sonata** tries to use **Lua** efficiently, taking into account its possibilities and restrictions. 

Following modules are available for now:
* [array](https://github.com/mikhel1984/sonata/wiki/Example:-arrays) - multidimensional collections of elements
* [bigint](https://github.com/mikhel1984/sonata/wiki/Example:-bigint) - arbitrary long integer numbers
* [complex](https://github.com/mikhel1984/sonata/wiki/Example:-complex) - complex numbers
* [const](https://github.com/mikhel1984/sonata/wiki/Example:-const) - collection of constants
* [files](https://github.com/mikhel1984/sonata/wiki/Example:-files) - routines for working with data files
* [gnuplot](https://github.com/mikhel1984/sonata/wiki/Example:-gnuplot) - use **Gnuplot** for creating images
* [graph](https://github.com/mikhel1984/sonata/wiki/Example:-graph) - simple operations with graphs
* [matrix](https://github.com/mikhel1984/sonata/wiki/Example:-matrix) - operations with matrices
* [numeric](https://github.com/mikhel1984/sonata/wiki/Example:-numeric) - some numerical evaluations, such as integration, differentiation, solving equations
* [polynom](https://github.com/mikhel1984/sonata/wiki/Example:-polynom) - manipulations with polynomial objects
* [rational](https://github.com/mikhel1984/sonata/wiki/Example:-rational) - operations with rational numbers
* [special](https://github.com/mikhel1984/sonata/wiki/Example:-special) - special functions
* [stat](https://github.com/mikhel1984/sonata/wiki/Example:-stat) - some statistical functions
* [struct](https://github.com/mikhel1984/sonata/wiki/Example:-struct) - base data structures
* [units](https://github.com/mikhel1984/sonata/wiki/Example:-units) - units conversation and other operations

Program includes a help system for most of functions and modules. It also can be easily translated to other languages by adding localisation files.

**Sonata LC** works in standard **Lua** console interpreter. It requires version 5.3, but compatible with 5.1 and 5.2 as well. 