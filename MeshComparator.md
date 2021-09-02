# MeshComparator class

## Private Members:

* ### Graph* g1
   * The first graph to compare. This is assumed to be the largest graph by area.

* ### Graph* g2
   * The second graph to compare. This is assumed to be the smallest graph by area.

* ### double x_bound_min
   * The minimum x boundary

* ### double y_bound_min
   * The minimum y boundary

* ### double x_bound_max
   * The maximum x boundary

* ### double y_bound_max
   * The maximum y boundary

* ### double cut
   * The calculated amount of cut volume

* ### double fill
   * The calculated amount of fill volume

## Public Members:

* ### MeshComparator::MeshComparator(Graph* _g1, Graph* _g2)
   * Constructor function which sets the graphs to be compared and automatically calculates the minimum and maximum boundaries.

* ### MeshComparator::calculateCutFill()
   * Calculates the cut and fill volumes between the two graphs. Results are stored in the `cut` and `fill` member variables.

* ### MeshComparator::getCutAmount()
   * Returns the calculated cut volume

* ### MeshComparator::getFillVolume()
   * Returns the calculated fill volume