# Point class

## Private members:
* ### double x;
    * The x-coordinate of the point.
* ### double y;
    * The y-coordinate of the point.
* ### double height;
    * The height of the point

## Public members:
* ### Point::Point()
    * Empty constructor function. Automatically sets all members to 0.

* ### Point::Point(double _x, double _y, double _height)
   * Constructor function which sets the member variables according to the parameters.

* ### double Point::get_x()
   * Returns the x-coordinate of the point.

* ### double Point::get_y()
   * Returns the y-coordinate of the point.

* ### double Point::get_height()
   * Returns the height of the point.

* ### double Point::distance(Point* _p)
   * Calculates and returns the distance between the point and the point given in the parameter

* ### bool Point::operator==(Point* _p)
   * Tests if the point is equal to the point given by the parameter.