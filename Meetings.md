# Meetings

## Supervisor Meetings

### 2023-05-17 11:00
#### Agenda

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