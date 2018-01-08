### Set :: Cycles

The moves parameter will determine how many Monte Carlo cycles to perform for the entire simulation. A cycle consists of N Monte Carlo moves which is set by the corresponding [Set::Moves](https://github.com/mrnucleation/ClassyMC/wiki/Set-::-Moves) command. To make a cycle roughly equivalent to one Molecular Dynamics time step, set the number of moves per cycle equal to the number of particles in the system. 

**Format:**
```
  set cycles (number of cycles)
```

**Example:**
```
  set cycles 10000
```