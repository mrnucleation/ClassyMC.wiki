## Trajectory :: XYZ

This Trajectory style periodically outputs the coordinates of the system in a simple XYZ file format.

**Format:**
``` 
  xyz (box number) (output frequency) "FILENAME"
```

**Examples:**
``` 
  xyz 1 100 "MyDump.xyz"
  xyz 1 100 "MyDump&.xyz"
```

Note: If the & character is used within a file name this is automatically replaced with the thread ID when running in parallel. This directs each thread to output to it's own trajectory file and is recommended when running in "embarrassingly parallel" mode