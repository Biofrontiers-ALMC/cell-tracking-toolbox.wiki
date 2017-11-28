# Introduction to particle tracking

One of the main goals in timelapse image analysis is to be able to identify and track objects throughout a movie. In other words, we want to link together a number of discrete measurements in time belonging to a single object.

## The linear assignment framework

The linear assignment problem is a basic exercise in combinatorial mathematics. It is often posed as a question of efficiency: Say you have a number of workers and tasks. There is a cost (e.g. time, money) for each worker to carry out a task. What are the optimal worker-task assignments which minimizes the total cost?

Many algorithms have been used to solve this problem. In this toolbox, we currently employ the Jonker-Volgenant algorithm (details are in the [Core Algorithms](#core-algorithms) section below).

## Calculating assignment cost

### Linking

### Starting and stopping a segment


## Mitosis detection






## Comparison with other single-particle tracking approaches

The most accurate solution is to employ multiple-hypothesis tracking. However, this type of tracking can be computationally expensive.




# Core Algorithms

* The Hungarian algorithm/Munkres algorithm
* The Jonker-Volgenant algorithm





## References

This project is based on the single-particle tracking work by Jaqaman et al., employing the linear assignment framework.
