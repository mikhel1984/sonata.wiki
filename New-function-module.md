### How to add function
Since **LuaCalculus** modules are standard **Lua** modules, you just need to write the function in **Lua** without any additional requirements. But if you want also add description, remember about some key points. 

Every module includes table _about_. Functions are the keys of this table, while the values are sequences of three strings: function name, function description and the name of subsection (subsection names are predefined in module _help_, but you can introduce your own, if you wish). For example, if you write the function for QR transform of the matrices, the result can be the following. 

    matrix.qr = function (m)
       -- some logic
    end
    matrix.about[matrix.qr] = {"qr(m)", "QR transformation of the matrix.", "base"}

In modules instead of 'base' is typically used variable _help.BASE_ with the same string.

You also can add your function into the test block (represented as a multiline comment, encapsulated into `--[[!! ... ]]` elements). Each test block is separated from others using blank line. Result of calculation should be saved into variable _ans_. The expected value is separated with 'arrow', --> means strict equality and --~ is approximate equality. 

### How to add new module
Of course, you can write standard **Lua** module and call it using _require()_ function. But in order to integrate it into **LuaCalc** architecture, you should follow some rules.

First of all, create a new file in the _liblc_ folder. The easiest way to do it is to call the **LuaCalculus** template generation.

    lua calc.lua -new my_module Alias "Description"

First argument after the flag _new_ is the module name (for example _matrix_), the second is the short alias (e.g. _Mat_), the third one is a string with short module description. Note that in the existing modules alias starts from capital letter, but it is just a recommendation. 

The result will be saved to the _liblc_ directory with extension _lua_. Open it with any text editor. File contains three main blocks: description, testing and module definition. Description is represented in **LuaDoc** form, as like as functions comments. For tests see previous section. As for module logic, the template contains some base fields and examples, which you can delete if you want. It also contains base functionality for the help system, it is better not to remove it. 

The second step is adding the new module to the table _import_ in file _calc.lua_. Just add it in form

    -- modules
    import = {
        ...
    my_module = "Alias",
        ...
    } 

and it will be available for use in **LuaCalculus**.

