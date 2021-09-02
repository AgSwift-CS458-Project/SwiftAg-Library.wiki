# Graph class

## Private members:

* ### unordered_map<Point*, double> points
   * A list of all points in the graph

* ### unordered_map<Edge*, bool> edges
   * A list of all edges in the graph

* ### unordered_map<Triangle*, int> triangles
   * A list of all triangles in the graph

## Public members:

* ### Graph::Graph()
   * An empty constructor.

* ### void Graph::addPoint(Point* _p)
   * Adds the point to the points unordered_map. The key is a pointer to the point object, and the value is its height.

* ### void Graph::addEdge(Edge* _e)
   * Adds the edge to the edges unordered map. The key is a pointer to the edge object, and the value is the same as its canDelete member.

* ### void Graph::addTriangle(Triangle* _t)
   * Adds the triangle to the triangles unordered_map. The key is a pointer to the triangle object, and the value is an integer set to 0.

* ### void Graph::removePoint(Point* _p)
   * Removes the point given by the parameter.

* ### void Graph::removeEdge(Edge* _e) 
   * Removes the edge given by the parameter.

* ### void Graph::removeTriangle(Triangle* _t)
   * Removes the triangle given by the parameter.

* ### int Graph::pointCount()
   * Returns the number of points in the graph

* ### int Graph::edgeCount()
   * Returns the number of edges in the graph

* ### int Graph::triangleCount()
   * Returns the number of triangles in the graph

* ### unordered_map<Point*, double> Graph::getPoints()
   * Returns the points on the graph

* ### unordered_map<Edge*, bool> Graph::getEdges()
   * Returns the edges on the graph

* ### unordered_map<Triangle*, int> Graph::getTriangles()
   * Returns the triangles on the graph

* ### bool Graph::hasTriangleContainingPoint(Point* _p)
   * Returns true if the graph has a triangle containing the point in the parameter.

* ### Triangle* getTriangleContainingPoint(Point* _p)
    * Returns a pointer to the triangle containing the point given in the parameter.

* ### bool Graph::delaunayTest(Triangle* _t)
   * Returns true if the triangle given by the parameter is a Delaunay-compatible triangle; that is, the circumcircle of the triangle does not contain any points on the graph.

* ### void Graph::generateDelaunayTriangulation()
   * Generates a Delaunay triangulation of the points in O(N^3) time.

* ### void Graph::bowyerWatsonTriangulation()
   * Generates a Delaunay triangulation of the points using the Bowyer-Watson algorithm.