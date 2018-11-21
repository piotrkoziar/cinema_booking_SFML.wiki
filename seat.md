seat is a class which represents a seat in cinema. It is a subclass of class OnScreen, so it can be easily drawn.
Class members:
### bool m_is_free, bool m_is selected
should be set as false when a seat is booked/selected
### int m_row, int m_nr
place of a seat in a room
### constructor
seat objects are made only in a 2D array, so there is no place for arguments
### member functions
simple getters and setters