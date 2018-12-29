**Sonata** have several options which could be castomized. In order to change it, open file _sonata.lua_ and find section _CONFIGURATION_. To change configuration, uncomment global LC-variables and write here your settings.

* LC_LOCALIZATION. Contains name of localization file, located in _locale_ folder. If there is no your language here, you can create file yourself (see wiki for [Localization](https://github.com/mikhel1984/sonata/wiki/Localization)).
* LC_USE_COLOR. If you work in **Linux** and use **Lua** 5.3, uncomment it to colorize the program messages. In other cases you could see some strange sequences of characters. 
* LC_DEFAULT_MODULES. Here you can define list of modules for loading by default when the program is started.
* LC_ADD_PATH. Add here path to the folder with _sonata.lua_ if you want to call it from other folders, for example, if you are going to create **bash** alias. 