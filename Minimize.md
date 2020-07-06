### Minimize

This command starts a minimization run.  This will attempt to move the atom positions such that the energy of the system reaches a local minima. This uses a gradient descent scheme that uses the LearnRate variable (set learnrate) to determine the step size. 

Note: Currently rigid optimization is not implemented. 

**Format:**
```
  Minimize (BoxNum)
```

**Set Commands that Minimize uses:**
```
  set ETol (energy units)
  set learnrate (real value)
```
