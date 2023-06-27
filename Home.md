The shortest path problem is a classic problem in optimisation with many applications, e.g., in transportation.

In real-world applications, it is common to impose additional constraints on the path, e.g., certain nodes must be visited on the way, or additional resource constraints must be respected. Whereas the shortest path problem can be solved in polynomial time, the addition of constraints leads to a complexity shift: the problem becomes NP-hard.

The goal of this project is to thoroughly study algorithms for solving the constrained shortest path problem. Possible directions:

<aside>
Welcome to the team! Our mission is to…

- Compare SAT, constraint programming, pseudo-Boolean solving, and mixed-integer programming for the constrained shortest path.
- Tailor the variable and value selection heuristic of a SAT/CP solver to better solve the constrained shortest path problem.
- Analyse different shortest path propagators, e.g., a dedicated propagator and a linear programming propagator. Possible questions:
    - Are the two propagators fundamentally different?
    - Are the explanations produced comparable, or complementary?
    - Is the propagation strength equally good?
    - Would adding additional auxiliary variables strengthen the propagation / conflict analysis?
    - Which propagator has better performance in practice?
</aside>

## Useful papers

SAT: http://www.aloul.net/Papers/faloul_iceee06.pdf

SAT research of some SAT guy(not only SP, but pretty extensive): http://www.aloul.net/research.html

https://ojs.aaai.org/index.php/SOCS/article/view/18220/18011 (**An SAT-Based Approach to Cooperative Path-Finding Using All-Different Constraints**) (the shortest thesis ever)

https://ieeexplore.ieee.org/abstract/document/6907707?casa_token=-T1tQasjXpEAAAAA:5zCjVeD4BS6edlNuQFXHcmKfCVDF_aNbTC4UrC6bbFQmeLaA6MLzb0gkUDAnPz66tRHx35g (**A language for robot path planning in discrete environments: The TSP with Boolean satisfiability constraints**)

MIP: https://onlinelibrary.wiley.com/doi/abs/10.1111/itor.13299 (**MIP formulations for induced graph optimization problems: a tutorial**) (Looks to treat the following topic maximum or minimum (weighted or not) induced subgraphs with certain properties though I could not access it through Delft)

https://www.sciencedirect.com/science/article/pii/S0377221716000084 (**Integer programming formulations for the elementary shortest path problem**)

https://link.springer.com/article/10.1007/s11590-018-1340-0#Bib1 (Mixed-integer programming approaches for the tree t∗-spanner problem) (It is specifically for Spinner tree, but might be useful as a reference how some stuff are encoded in MIP)

https://www.sciencedirect.com/science/article/pii/S0377221704000840(**The shortest path problem with forbidden paths**) (Talks about some new algorithms for shortest paths, it is not really related to MIP, though it references it on a few places)

https://www.bernabe.dorronsoro.es/vrp/index.html?/Problem_Instances/CVRPTWInstances.html(**The VRP Web)(Contains instances for the vehicle routing problem, **not actually a paper)

## Final Report
[IDMP_Final_Report (22).pdf](https://github.com/tudyoctav/IDMP-Constrained-Shortest-Path/files/11881207/IDMP_Final_Report.22.pdf)

## Schedule
![schedule](https://github.com/tudyoctav/IDMP-Constrained-Shortest-Path/assets/59020232/49a2eaaf-dbd1-4d5c-97bf-9fcdc1184efa)

## Grade

![Grade](https://github.com/tudyoctav/IDMP-Constrained-Shortest-Path/assets/59020232/f3a95812-77de-4730-8ebc-3597ddc8ccb7)
