seat is a class which represents a seat in cinema. It is a subclass of class OnScreen, so it can be easily drawn. Private section informs if seat is booked/selected (bool m_is_free, m_is selected) and which place does seat has in room (int m_row, m_nr).
### constructor
seat objects are made only in a 2D array in class room, so there is no place for arguments
### member functions
provides booking/selecting functionality, simple getters and setters.