### Set :: Moves

The moves parameter will determine how many Monte Carlo moves to perform each simulation cycle. To make a cycle roughly equivalent to one Molecular Dynamics time step, set the number of moves per cycle equal to the number of particles in the system. 

**Format:**
```
  set moves (number of moves)
```
**Example:**
```
  set moves 10000
```

Note: The total number of moves per simulation is equal to the number of cycles multiplied by the number of moves.