**Sonata** has several options which could be customized. In order to change it, open file _sonata.lua_ and find section _CONFIGURATION_. To change the configuration, uncomment global variables and write here your settings.

* SONATA_LOCALIZATION. Contains the name of localization file, located in _locale_ folder. If there is no your language here, you can create the file yourself (see wiki for [Localization](https://github.com/mikhel1984/sonata/wiki/Localization)).
* SONATA_USE_COLOR. If you work in **Linux** and use **Lua** 5.3, uncomment it to colorize the program messages. In other cases, you could see some strange sequences of characters. 
* SONATA_DEFAULT_MODULES. Here you can define the list of modules for loading by default when the program is started.
* SONATA_ADD_PATH. Add here a path to the folder with _sonata.lua_ if you want to call it from other folders, for example, if you are going to create **bash** alias. 