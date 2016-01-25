## Container 101
Operational researchers have defined the "**3D - Container Loading Problem**" as a fundamental problem of operating supply chains efficiently.  The problem simply expressed as a three-dimensional packing problem loading a subset of rectangular boxes into a rectangular container of fixed dimensions such that the volume of the packed boxes is maximized. 

<img src="https://github.com/ContainerAideR/Overview/blob/master/img/40container.png" width="200" height="100" />
<img src="https://github.com/ContainerAideR/Overview/blob/master/img/loaded_container.png" width="200" height="100" />
<img src="https://github.com/ContainerAideR/Overview/blob/master/img/container2.png" width="200" height="100" />

Seems simple to solve, but just iterating over possible combinations, item orientations and sub-grouping will exhaust resources,time and increase costs without achieving efficiencies.  Various computing algorithms have different conditions which make them appropriate to achieve the optimal solutions.  Adding an additional level of complexity with practical constraints such as:
* Loading Sequence
* Orientations
* Stacking Orders
* Load Bearing Capacity
* Cargo Stability - Balance Control
* Weight Distribution
* Weakly Heterogeneous, Identical items and non-Heterogeneous items.

Through the power of computing a meta-heuristic approach can be used in combination with a Greedy Randomized Adaptive Search Procedure (GRASP) algorithm. GRASP is an iterative procedure combining a constructive phase and an improvement phase. Maximal usage of the space is the objective of highest priority, and searching for the greatest level of unused space is the focus for the algorithm. 

There are many different heuristic approaches:
* Wall building approach
* Stack building approach
* Horizontal layer building approach
* Block building approach
* Guillotine cutting approach

Using a Constructive Block approach, various item types are parameterized within a block.

Types of items:  
<img src="https://github.com/ContainerAideR/Overview/blob/master/img/types.png" width="400" height="300" /><img src="https://github.com/ContainerAideR/Overview/blob/master/img/container3.png" width="100" height="200" />  
Walls and Stacks are viewed as columns or layers of these blocks. Each time a block is placed in an empty space the new empty spaces are generated.  Viewed inversely, the focus is to maximize the unused space.
