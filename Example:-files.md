Module _files_ includes some routines for working with data files and texts. 

    import 'files'

In particular, you can can read and write data, separated with some character.

    t = {{1,2,3},{4,5,6},{7,8,9}}
    File.dsvWrite('myFile',t,';')
    t2 = File.dsvRead('myFile',';')

It is possible to read text file to string or import **Lua** table.

    File.tblImport('myTable')    -- get Lua table
    File.read('myTable')         -- read all to string

You can iterate over a string which include some separator.

    str = 'abc//defg//hijkl//mnop'
    for s in File.split(str, '//') do some_logic end