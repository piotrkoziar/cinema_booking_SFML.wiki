track contains information such as in which room, when, which movie is shown. This class contains pointers to movie, room, tm objects. 
### update member function 
this function updates text (object from parent class OnScreen). Should be called every time m_movie, m_date or m_room has changed.
### track_v vector
pointer to every created track object is added to this vector. Pointer is deleted when object's destructor is called.
### tm date
tm is a structure from ctime library. It has 9 member variables responsible for, among others, year, month, day, hour, minute. 