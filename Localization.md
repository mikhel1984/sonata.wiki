### How to set the language
**Sonata** uses _lng_-files to define the translation of the dialogue and help messages. These files are placed in the folder _locale_. If you have found the desired language in this folder, open _sonata.lua_ in a text editor, replace _ru.lng_ with the correspondent file name and remove the comments (sign -- in the beginning of the line). For example, the result can be the following

    -- Uncomment to set the localization file
    LC_LOCALISATION = "eo.lng"

### How to create a new localization file
In order to create new _lng_-file, call

    lua sonata.lua --lng language_notation

The _language notation_ can be arbitrary but it is better to use standard variants like _fr_, _es_, etc. Your file with name _notation.lng_ will be saved into _locale_ folder. Flag --lng can be reduced to -L. 

Open your file in text editor. The file has a structure of **Lua** table, where keys are the names of functions and values are descriptions. All strings are written in English and commented, single lines are commented with sign --, while for multiline --[=[ _some text_ ]=]. In order to prepare the file for localization, translate descriptions and remove the comment signs. For example 

    -------------- main.lua ---------
    Main = {
        ...
    ["ln(x)"]  =  [[Натуральный логарифм.]]
        ...
    },

Only uncommented lines will take part in localization, so you can translate only part of the file. Don't forget to add language title and your name on the top of file!

### How to update _lng_-file
The command for updating is the same as for creating a new file. For example, for Esperanto call

    lua sonata.lua -L eo

All new strings will be commented and written in English. Remember that the sequence of lines will be changed. 

### How to know the current localization 
Call _lng_ command without additional arguments, i.e.

    lua sonata.lua -L