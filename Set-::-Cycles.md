### Set :: Cycles

The moves parameter will determine how many Monte Carlo moves to perform each simulation cycle. A cycle consists of N Monte Carlo moves which is set by the corresponding Set::Moves command.  To make a cycle roughly equivalent to one Molecular Dynamics time step, set the number of moves per cycle equal to the number of particles in the system. 


**Example:**
```
  set cycles 10000
```