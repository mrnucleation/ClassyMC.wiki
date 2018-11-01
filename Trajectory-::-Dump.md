## Trajectory :: Dump

This Trajectory style outputs the coordinates of the system in a [LAMMPS](https://lammps.sandia.gov/) style dump file. 

**Format:**
``` 
  dump (box number) (output frequency) "FILEPATH"
```

**Example:**
``` 
  dump 1 100 "MyDump.lammpstrj"
  dump 1 100 "MyDump&.lammpstrj"
```

Note: If the & character is used within a file name this is automatically replaced with the thread ID when running in parallel. This directs each thread to output to it's own trajectory file and is recommended when running in "embarrassingly parallel" mode
