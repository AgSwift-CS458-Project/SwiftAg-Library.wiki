# Edge class

## Private members:
* ### Point* a
   * The 'A' point of the edge.
* ### Point* b
   * The 'B' point of the edge.
* ### bool canDelete
   * A boolean determining if the edge can be deleted. May be used in some triangulation algorithms.

## Public members:
* ### Edge::Edge()
   * An empty constructor function. Creates two empty points and sets A and B to those points.

* ### Edge::Edge(Point* _a, Point* _b)
   * A constructor function which sets the end points to the points given by the parameters

* ### Point* Edge::get_a()
   * Returns the A point of the edge.

* ### Point* Edge::get_b()
   * Returns the B point of the edge.

* ### void Edge::setDelete(bool _d)
   * Sets the canDelete member to the value given by the parameter.

* ### bool Edge::getDelete()
   * Returns the value of the canDelete member.

* ### bool Edge::containsPoint(Point* _p)
   * Returns true if the edge contains the point given by the parameter; returns false if it does not contain the point.

* ### double Edge::length()
   * Calculates and returns the length of the edge

* ### bool Edge::intersects(Edge* _e)
   * Returns true if this edge and the edge given by the parameter intersect with each other, but not at a shared end point.

* ### bool Edge::operator==(Edge* _e)
   * Returns true if this edge and the edge given by the parameter are equivalent. This should return true if the end points are flipped.