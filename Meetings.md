# Meetings

## Supervisor Meetings

### 2023-06-09 15:00

#### Report

* Split it even further
  * Problem: number of nodes



#### Node constraint

* Find literature for it



#### Graph generation

* Rethink distribution of task on graph



#### Sat

* Disregard arrival time



#### Cp

* Restart strategy for resource makes sense since it helps identifying `expensive` edges
  * This doesn't help for node

#### Next meeting:

building 28: Friday 16 - 16:00 - 17:00


#### Tasks: (should all be done before thuesday morning.

- [ ] Everyone should define their respective technical section
- [ ] Problem definition (Lola & Nevena)
- [ ] Graph generation (Octav)
- [ ] Experimental setup (Jop)
- [ ] Related work (Jeroen)

### 2023-06-02 16:00

#### Data Generation

* White layout
* Explode columns to have a rows showing the input variables and data

#### Graph Generation

* Time window
  * Start from upper bound 
  * Full Random
  * No something(????)
  * Difficult 
  * Infeasible
* Konstantin based on cities
  * `Collect_cities.py`
    * Take a database of cities
    * filter it out by conditions
    * generate graphml with travel time
    * see `-h`
  * `subsample.py`
    * based on graphmls generated
    * picks city picks 2 nodes with max travel time
    * see `-h`

#### Tasks

- [ ] Graph generation (Octav)
- [ ] Converter from graphml to .txt (Nevena)
- [ ] set up the last lab (Jop)
- [ ] Report
  - [ ] Introduction (adapted from proposal)
  - [ ] related work (adapted from proposal, not )
  - [ ] Problem definition
  - [ ] Methodology (adapted from proposal)

### 2023-05-24 09:00
* ask about sources of real-world graph data
* ask about clustering [paper](https://pubsonline.informs.org/doi/pdf/10.1287/opre.35.2.254?casa_token=9J_l-h9DXicAAAAA:Tl1PK_xbIcA5hiQ0lGEAY64dbb8Knz60Xyfv-ARQUa9WqiJPeV5OrZZFNRTqLF2VmKWzug48ZQ) which uses another VRP as [source](http://www.numdam.org/item/RO_1976__10_1_55_0.pdf)
* ask about circuit [paper](https://people.eng.unimelb.edu.au/pstuckey/circuit/explainingcircuit.pdf)

#### CP

* Minizinc compiles to FlatZinc
* Use debug mode in IDE
* Fire command that invokes gecode from Minizinc
* Gecode path propegator predates the deUna paper

#### Benchmark Generation

* Split in instance groups
  * i.e. sparse/ dense graphs
* Look at MiniZinc documentation Gecode directives
* Run instances not locally but on cluster
  * Run on delftBlue
* 5 minute time-out, probably more sensical

#### SAT

* Might not really be an option for time windows 

* Number of cluases scales with number of paths
  * Exponential number of clauses
* Try different solvers
  * `minisat` is a s simple as possible
  * `Cadical` might be good

#### New problem: Soft Node Constraint

* Node constraint with allowing skipping with penalty
* Set of nodes you should visit
* But you are allowed to skip nodes with a penalty for that node



#### Some problems are hard to implement

* Focuss on easy problems
* Investigate capabilities of CP for problems that are hard to implement for not CP solvers.
  * Additional problem formulations

#### Tasks

- [ ] Instance
  - [ ] Graph generation
  - [ ] Constraint generation
  - [ ] Different difficulty cluases
  - [ ] Different generation techniques
    - [ ] topological
    - [ ] tree based
    - [ ] clustering
- [ ] Model for weighted node constraint (with penalty)
- [ ] Report
  - [ ] Everyone write their own model
  - [ ] Write introduction

Next meeting:Friday 16:00

* If Jeroen and Jop don't have a meeting else 17:00
### 2023-05-17 11:00
#### Answers from supervisor:

* His Github username?
  * Konstantin will make a profile and send a link
* Is there a format or example report for the final report?
  * Konstantin did not know of one but the [BrightSpace](https://brightspace.tudelft.nl/d2l/lms/dropbox/user/folder_submit_files.d2l?db=104611&grpid=531673&isprv=0&bp=0&ou=499321) assignment contains a `.tex` file.
* Is there some easy to use standard for instance layout files?
  * [GraphML](http://graphml.graphdrawing.org/) instances might work
* Lola might have specific questions concerning the Gecode solver.
  * Making CP models in MiniZinc was fine, no need to put them into C++.
    * But not for SAT and MIP
* How to do minimization and maximization, in PySat?
  * see: [Sat notes](#SAT-notes:)

#### Notes:

##### General Notes:

* Use linux or BSD for C++ development
  * At least for development
* Minizinc has Syntax similar to C structs 
* Next meeting: **Wednesday 24th 9:00**
  * Also decide new time slot for following meetings
* Add citations in paper draft.
  * Also share with Konstantin
    

##### Full Resource constrained path:

* Official term **time window shortest path**.
* Have resource called time
* accumulate after each edge
* TODO insert foto
* Chapter shortest path: Collumn generation book
  * Some other chapter but in the book

##### Non overlapping CSP:

* Not really a truly shortest path problem.
* De Una mentions it as an experiment and mentions some other paths, which we could read.
* Thing to do if there is we have time to spare.
  * sort of out of scope, since it is not really a CSP instance.

##### Gecode:

* MiniZinc route might be more feasible than C++ with Gecode
  * We need to make sure that the compiled output of MiniZinc is what we expect(i.e. no weird constraints).
    * Use breakpoints, debug mode, etc to verify that it is how we expect it.
  * Global constraint should be added to MiniZinc, then we can implement a propegator for these constraints inside Gecode. 

##### SAT:

* Look for MAXSat solver:

  * We might be able to use the one defined in the [PYSAT examples documentation](https://pysathq.github.io/docs/html/api/examples/fm.html)

* We should use Dimacs format and pass that to a MAXSat solver.

  * Set up WCNF encode also if soft or hard and it's penalty.

    * Hard clause: satisfy all hard clauses


    * Soft Clause: Satisfy as many as possible but failure 
      * Add soft clause for each edge and add to solver.
        * So penalty for adding soft clause is edge length.

##### Graph representation:

* [GraphML](http://graphml.graphdrawing.org/) 
* Still not really clear how to present the constraints.
* For every model should there be some pre-porccessing such that the graph can be injected into the model.

#### Images from meeting


<img src="https://github.com/tudyoctav/IDMP-Constrained-Shortest-Path/assets/59020232/09176193-ec95-4504-b321-a38af7da1972" alt="drawings" width=30%>
<img src="https://github.com/tudyoctav/IDMP-Constrained-Shortest-Path/assets/59020232/75707850-7ced-4bdd-8c58-1c78c91ae78d" alt="octav_notes_1" width=30%>
<img src="https://github.com/tudyoctav/IDMP-Constrained-Shortest-Path/assets/59020232/6f612e6d-d486-45e6-9a2d-92ff654a03eb" alt="octave_notes_2" width=30%>

left: drawing from meeting room.<br>
middle: Octav's drawing for layout of instance file.<br>
right: Octav's second drawing for layout of instance file<br>

#### Tasks for next meetings

* Meet at **Saturday: 11:00 online**

* finish models
* Make input instances injectable 
* Read propegator Gecode manual (Everyone, not that important for Jeroen)
* Think about/start on instance generation (Jeroen)


## Team Meetings

### 2023-05-16 19:00
#### topics
##### Nevena: 

* Problems with environment on getting PySat to working
* Currently trying to use a different version of python, hoping that will work

##### Lola:

* Struggling with how to model constraints in C++/Gecode
* Setup did not work initially but works now
* Has a working setup in MiniZinc and it only needs to be ported to Gecode

##### Jop:

- Set up works 
- Does not know how to do proper minimization in PySat 
  - Currently uses a manually implemented linear search
- How do we format problem instances such that they are easily passable?

##### Jeroen:

* Has functionality for lower and upper bound for partial resource constraint

* Struggling with full constrained shortest path

  * could not find full formulation for full resource constrained in the paper

* Has a pretty nice format

  



#### Questions for supervisor:

* His Github username?
  * To add him to the report
* Is there a format or example report for the final report?
  * We could also check the templates from brightspace.
* Is there some easy to use standard for instance layout files?
* Lola might have specific questions concerning the Gecode solver.
* How to do minimization and maximization, in PySat?
  * there did not seem to be a build in function that does this
* More interesting problems?
  * Also discuss the problems we picked.



##### task for tomorrow:

* Think a bit about how to structure the instance files.

* Jeroen might be able to start working on bench mark creator.
  * Not really a task for tomorrow though.





