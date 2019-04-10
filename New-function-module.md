### How to add function
Since **Sonata** modules are standard **Lua** modules, you just need to write the function in **Lua** without any additional requirements. But if you want also to add a description, remember about some key points. 

Every module includes a table _about_. Functions are the keys of this table, while the values are sequences of three strings: function name, function description and the name of subsection ("basic" in case of omitted subsection). For example, if you write the function for QR transform of the matrices, the result can be the following. 

    matrix.qr = function (m)
       -- some logic
    end
    matrix.about[matrix.qr] = {"qr(m)", "QR transformation of the matrix.", "decomposition"}

You also can add your function into the test block (represented as a multiline comment, encapsulated into `--[[TEST ... ]]` elements). Each test block is separated from others using a blank line. The result of calculation should be saved into variable _ans_. The expected value is separated with 'arrow', --> means strict equality and --~ is approximate equality. 

### How to add a new module
Of course, you can write standard **Lua** module and call it using _require()_ function. But in order to integrate it into **Sonata** architecture, generate your module from the template:

    lua sonata.lua --new moduleName Alias "Description"

The first argument after the flag _new_ is the module name (for example _matrix_), the second is the short alias (e.g. _Mat_), the third one is a string with short module description. Note that in the existing modules alias starts from capital letter, but it is just a recommendation. 

The result will be saved to the _sonatalib_ directory with extension _lua_. Open it with any text editor. The file contains three main blocks: description, testing and module definition. The description is represented in **LuaDoc** form, as like as functions comments. For tests see the previous section. As for module logic, the template contains some basic fields and examples, which you can delete if you wish. The template also contains base functionality for the help system, it is better not to remove it. 

The second step is adding the new module to the table _import_ in file _sonata.lua_. Just add it in form

    -- modules
    import = {
        ...
    moduleName = "Alias",
        ...
    } 

and it will be available for use in **Sonata**.

