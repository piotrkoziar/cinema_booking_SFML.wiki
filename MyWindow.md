class used to create the main window. It contains objects from SFML Graphics library such as Texture, Text, Font, RectangleShape responsible for the interface: buttons, text, background. It also has pointers used in  functions mode1, mode2, mode3 and mode4 during making an order process.
### operator friend functions
they are used to improve working with tm class objects.
### mode1
The purpose of this function is to recognize or create user. User should type his name. When the user is set, mode2 is called.
### mode2
here user can switch between dates and there are track displayed for every date. User should select one. When he do, mode3 is called.
### mode3
in mode3 room for chosen track is displayed, and user should select seats. He can also return to mode2. If the button3 is pressed, finish_order and mode4 functions are called.
### mode4
this function displays text informing that order is complete and, after button3 is pressed, set text back to initial value.  