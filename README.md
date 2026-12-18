# Dir-Explorer

## Description
Console application for easier movement through directories (since W11 File Explorer tends to be annoyingly slow). <br>
Run with ```python dir_explorer.py```.

## Requirements
- The [ConsoleListInterface](https://github.com/MihneaZar/ConsoleListInterface/) library for the console interface;
- The [filetype](https://pypi.org/project/filetype/) library for checking if files are images;
- The [Send2Trash](https://pypi.org/project/Send2Trash/) library for sending files to trash / recycle bin;
- The [pyperclip](https://pypi.org/project/pyperclip/) library for copying paths to clipboard;
- The [PyYAML](https://pypi.org/project/PyYAML/) library for help page and switching running type menus.

## Creating a Windows Alias
Since this application was developed as a console-based (faster) equivalent to Windows File Explorer, being able to run it from any directory is pretty much essential. <br>
The ```explore.bat``` file is provided to be used as the alias. The name can be changed to anything else, to be used to run dir-explorer from any directory. <br>
To add the ```.bat``` file as an alias, the dir-explorer directory path must be added to the Path environment variable:
-  go to Control Panel -> System and Security -> System -> Advanced system settings (under Device Info); conversely, search for "Environment variables" in the search bar and click on "Edit the environment variables";  
- click on "Environment Variables" on the bottom right;
- search for "Path" in "User variables", select it, and click on "Edit...";
- click "New", and simply type the absolute path to the dir-explorer directory.

Now, the ```.bat``` file should be runnable from any directory (even without the extension). <br>
Theoretically, simply closing all consoles and re-opening one should allow you to use the alias, but in my experience, Powershell (if not Windows cmd too) requires you to restart your computer.

### Hotkey for dir-explorer
Additionally, a hotkey can be added for the dir-explorer application (for either the ```.bat``` file or running the Python script directly). <br>
The built-in Windows solution is creating a shortcut to the ```.bat``` file and adding a hotkey to it, but in my experience, hotkeys added like this tend not to be permanent (they seem to be lost on restart). Additionally, they are fixed to the ```Ctrl-Alt-{Key}``` format. <br>
A much more customizable solution is using a specialized hotkey app like [AutoHotkey](https://www.autohotkey.com/).
A simple ```.ahk``` script for creating a dir-explorer hotkey is:
```
#SingleInstance Force

; dir-explorer
!e::
Run explore.bat \path\to\Desktop\
return
```
Notably, it could also be ```python \path\to\dir_explorer.py``` and not even require a command alias or even a ```.bat``` file. However, don't forget to put all paths that contain spaces in double quotes ```""```!! <br>
Note that if you run dir-explorer this way without giving it a (valid) path argument, it will always start in the same directory as the ```.ahk``` file. <br>
Autohotkey (or equivalent) can be used for hotkeys to any number of runnable scripts and ```.exe``` files.

### Multiple aliases
As a rather useful sidenote, once the console recognizes a directory as part of the Path variable, any ```.bat``` files (and ```.exe``` files as well) within it can be run from any other directory. <br>
Therefore, a directory specifically for aliases can be made, to be able to universally run any batch script from it. <br>
Notably, the ```"%~dp0\dir_explorer.py"``` part in the ```explore.bat``` file needs to be changed to the absolute path of ```dir_explorer.py``` (since ```%~dp0``` is simply just the directory of the batch script). Don't forget to use double quotes ```""``` if the path has spaces!!

## Additional Information
The commands ```python dir_explorer.py -h``` or ```python dir_explorer.py --help``` explain how to give a path argument to the Dir-Explorer. <br>
Typing ```?``` while in the app will open the help menu. <br><br>
Only tested on Windows 11.

-------------------------------------------------------------------------

*Copyright (c) 2026 Mihnea Bogdan Zarojanu*
