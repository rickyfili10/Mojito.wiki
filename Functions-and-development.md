# Functions
Mojito, to facilitate development has integrated libraries created directly by its developers. The most used, in system, plugins, tools, gui etc is called "mojstd" (Abbreviation of Mojito Standard Library), it is located in the libs/ folder.
Inside the library, you can find many useful functions to ensure a simple interface between user and Mojito and the functions it provides are simple to use and configurable.<br>
This list contains the main functions provided by mojstd:
- ***ui_print(message, duration)*** --> This function allows you to write a message on the mojito screen for a certain number of seconds (e.g ui_print("Hello World!", 2) ). If you want to leave the writing printed on the screen until it is cleared with ***screen_clear()*** you can use ui_print("Hello World", unclear)<br><br>
- ***getinput()*** --> The following function draws a keyboard on the Mojito screen that can be used using the joystick or the "Key" keys.
they will do:<br><br>
    Key1 -> Del<br>
    Key2 -> Space<br>
    Key3 -> Enter<br><br>
- ***bk()*** --> This function is used to map the "Key" keys so that when one of them is pressed, an action like "break" happens. It is used as follows:<br>
if bk():<br>
...(code)...<br><br>


- ***getYN(text)*** --> This function display a box with 2 buttons and a text on the top of the screen where the user can choise yes or no. example:<br><br>

-------
Are you 21 years old? 

---   ---
YES   NO
---   ---

--------<br><br>

the function will return the choised answare. The use should be like: <br><br>
question = getYN("ask a yes/no question")
ui_print(question) # that will print the answare.