Mojito, in addition to the various functions already present, offers a function called "plugins", but what are they? Plugins are extensions for Mojito, they can be run at boot or run by external apps. To create one, you can simply use the standard Mojito libraries (src/libs/) and write your code. After that, put the written plugin inside the src/plugins folder. Don't worry if you wrote more than one file! You can sort the files into a folder created by you and leave the main file inside src/plugins/ ! Here is an example of a hello world plugin that starts at boot:<br><br>

*/home/kali/Mojito/src/plugins/boot/hello.py*
```
# To get started, import the libraries provided by python
import sys
import os

# After, write this (you can copy and paste) and then import the libraries provided by Mojito
parent_dir = os.path.abspath(os.path.join(os.path.dirname(__file__), '../..'))
# If the plugin is in "plugins/boot" write '../..' at the end of the above code, otherwise '..' is enough
sys.path.insert(0, parent_dir)

import libs.mojstd

ui_print("Hello World!")

```
Good! But if i want to update that?
There is a simple solution. Just add to Mojito/src/repos.txt your git url and your plugin directory, like here:<br><br>

*/home/kali/Mojito/src/repos.txt*
```
[...]
https://github.com/Name/{Plugin name}, /home/kali/Mojito/src/plugins/{Plugin name}
```
To do that automatically, just put this in your code:
```

repos_path = '/home/kali/Mojito/src/repos.txt'

# Add your git url and repo
with open(file_path, 'a') as file:
    file.write("https://github.com/Name/{Plugin name}, /home/kali/Mojito/src/plugins/{Plugin name}\n") 

```
