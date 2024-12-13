# Functions
Mojito, to facilitate development has integrated libraries created directly by its developers. The most used, in system, plugins, tools, gui etc is called "mojstd" (Abbreviation of Mojito Standard Library), it is located in the libs/ folder.
Inside the library, you can find many useful functions to ensure a simple interface between user and Mojito and the functions it provides are simple to use and configurable.<br>
This list contains the main functions provided by mojstd:
- ***ui_print(message, duration)*** -> This function allows you to write a message on the mojito screen for a certain number of seconds (e.g ui_print("Hello World!", 2) ). If you want to leave the writing printed on the screen until it is cleared with ***screen_clear()*** you can use ui_print("Hello World", unclear)<br>
- ***getinput()*** -> The following function draws a keyboard on the Mojito screen that can be used using the joystick or the "Key" keys.
they will do:
    Key1 -> Del<br>
    Key2 -> Space<br>
    Key3 -> Enter<br>
- ***bk*** -> This function is used to map the "Key" keys so that when one of them is pressed, an action like "break" happens. It is used as follows:<br>
if bk():<br>
    # execute something, like:<br>
    break<br>