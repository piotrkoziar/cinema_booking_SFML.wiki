room represents a room in a cinema. It contains information about rows number, selected seats, room id.
### room_v vector
public static vector, pointer to every created room object (except those created by copy constructor) is added to this  vector.
### m_pointer
is a [m_rows_in_room] x [m_seats_in_row] array of seat pointers. It is allocated in constructor.
### draw member function
it overrides function from parent class Drawable. It allows to draw screen and seats from m_pointer array.
### update member function 
takes RenderWindow (window where room is drawn) as argument and is responsible for checking if, and also which, seat was selected. 
### book_selected member function
this function is used to change seat status from selected to no-selected and booked. Used at finalising order.
### copy constructor
is necessary due to fact, that every track needs its own copy of room.
### destructor 
deletes objects pointed by m_pointer. Also it deletes the pointer to this room from room_v vector.