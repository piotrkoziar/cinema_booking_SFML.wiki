this class is a subclass to sf::Tranformable and sf::Drawable classes in order to provide easy drawing and simple transforms. It contains a Text (text), Texture (texture), RectangleShape (m_rectangleshape) variable members useful with displaying objects on screen.
### draw member function
it allows to draw both RectangleShape and Text on RenderTarget (usually window). It overrides the draw function from Drawable class. It is also virtual.
### other member functions
these functions are substitutes to ones from Transformable class. It was necessary to create them due to need, for example, to set position both for text and m_rectangleshape.
### resources
it is object from Resources class - class which is created to provide the font. Static object of this class (resources) contain member variable Font font, which is loaded from file during initialization (in the main.cpp file). This allows us to load font from file only once for all OnScreen objects.