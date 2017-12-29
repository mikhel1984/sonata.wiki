### How to set language
**LuaCalculus** uses _lng_-files to define the translation of the dialogue and help messages. This files are placed in the folder _locale_. If you found the desired language in this folder, open _calc.lua_ in text editor, replace _ru.lng_ with the correspondent file name and remove the comments (sign -- in the beginning of the line). For example, the result can be the following

    -- Uncomment to set the localisation file.
    LOCALISATION_FILE = "eo.lng"

### How to create new localization file
In order to create new _lng_-file, call

    lua calc.lua -lang language_notation

The language notation can be arbitrary but it is better to use standard variants like _fr_, _es_, etc. Your file with name _notation.lng_ will be saved into _locale_ folder. 

Open your file in text editor. Structure of this file is a **Lua** table, where keys are the names of functions and values are description. All strings are written in English and commented, single lines are commented with sign --, while for multiline --[=[ _some text_ ]=]. In order to prepare file for localization, translate descriptions and remove the comment signs. For example 

    -------------- main.lua ---------
    Main = {
        ...
    ["ln(x)"]  =  [[Натуральный логарифм.]]
        ...
    },

Only uncommented lines will take part in localization, so you can translate only part of the file. 

### How to update _lng_-file
Command for updating is the same as for creating new file. For example, for Esperanto call

    lua calc.lua -lang eo

All new strings will be commented and written in English. Remember that the sequence of lines will be changed. 

### How to know the current localization 
Call _lang_ command without additional arguments, i.e.

    lua calc.lua -lang