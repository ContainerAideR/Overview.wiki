## Container 101
Operational researchers have defined the "**Container Loading Problem**" as a fundamental problem of operating supply chains efficiently.  The problem simply expressed as a three-dimensional packing problem loading a subset of rectangular boxes into a rectangular container of fixed dimensions such that the volume of the packed boxes is maximized. 

<img src="https://github.com/ContainerAideR/Overview/blob/master/img/40container.png" width="200" height="100" />
<img src="https://github.com/ContainerAideR/Overview/blob/master/img/loaded_container.png" width="200" height="100" />
<img src="https://github.com/ContainerAideR/Overview/blob/master/img/container2.png" width="200" height="100" />

Seems simple to solve, but just iterating over possible combinations, item orientations and sub-grouping will exhaust resources,time and increase costs without achieving efficiencies.  Various computing algorithms have different conditions which make them appropriate to achieve the optimal solutions.  Adding an additional level of complexity with practical constraints such as:
* Loading Sequence
* Orientations
* Stacking Orders
* Load Bearing Capacity
* Cargo Stability - Balance Control
* Heterogenous or Identical items vs non-Heterogenous items.

Through the power of computing a meta-heuristic approach can used in combination with a Greedy Randomized Adaptive Search Procedure (GRASP) algorithm. 