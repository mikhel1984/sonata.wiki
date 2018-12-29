This module can be used in order to take into account units during the calculations or to perform conversation.

    import 'units'

Constructor allows to use arbitrary unit names. Part of standard prefixes are predefined in table _Unit.prefix_, you can supplement or change it. 

    a = Unit(1,'m/s')
    b = a:copy()
    f = 2*Unit('m/s')

For simple conversations should be defined the relations.

    Unit.add('h', Unit(60,'min'))      -- 1 hour is 60 minutes
    Unit.add('min', Unit(60,'s'))      -- 1 minute is 60 seconds

Now different combinations of units and prefixes can be used for conversation.

    c = a:convert('km/h')              -- return new object, obtained from a, or nil
    a['km/h']                          -- return just the result of conversation

Numeric value can be obtained with the help of operation 
   
   #a 

Main arithmetical operations and comparison are available.

    a + b
    a - c
    3 * b
    a / c
    b ^ 2.5

    a == b
    a < 2*c

In case of nonlinear conversations should be defined special an appropriate function, that takes current object and return new Unit element. For example, if we want to convert power from watts to dBm (i.e. _X dBm = 10*log(Y W / 0.001 W)_ ), function can be the following 

    d = Unit(1,'W')
    d:convert(function (x) 
                 return Unit(10*math.log((x/Unit(1,'mW')):simp(), 10), 'dBm')
              end) 

Function _simp()_ is used to reduce common units if they exist in result. 