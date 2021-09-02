# Triangle class

## Private members:

* ### Edge* ab
   * The AB edge of the triangle.

* ### Edge* bc
   * The BC edge of the triangle.

* ### Edge* ca
   * The CA edge of the triangle

## Public members

* ### Triangle::Triangle()
   * An empty constructor function. Automatically creates three empty edges/

* ### Triangle::Triangle(Point* _a, Point* _b, Point* _c)
   * A constructor function that creates edges AB, BC, and CA automatically from the points given in the parameters.

* ### bool Triangle::operator==(Triangle* _t)
   * Tests if this triangle and the triangle given by the parameter are equal to each other.

* ### bool Triangle::containsEdge(Edge* _e)
   * Returns true if the triangle contains the edge given in the parameter.

* ### Edge& Triangle::getEdge(int _index) 
   * Returns the edge given by the index value. (0 -> Edge AB, 1 -> Edge BC, 2-> Edge CA)

* ### bool Triangle::hasSharedEdge(Triangle* _t)
   * Returns true if this triangle shares an edge with the triangle given in the parameter.

* ### vector<Edge*> Triangle::getEdges()
   * Returns the edges of this triangle

* ### tuple<Point, double> Triangle::circumcircle()
   * Returns the circumcircle of this triangle, given by its center point and the radius.

* ### double Triangle::sign()
   * Returns the sign of the triangle. Used to determine if a point is contained within the boundaries of a triangle.

* ### bool Triangle::pointInTriangle(Point* _p)
   * Returns true if the point given by the parameter is contained within this triangle.

* ### double Triangle::getHeightAtPoint(Point* _p)
   * Calculates and returns the height at a point inside the triangle.