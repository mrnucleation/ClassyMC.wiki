## Trajectory :: XSF

This Trajectory style periodically outputs the coordinates of the system in an xsf format that is readable by [AENet](http://ann.atomistic.net/). 

**Format:**
``` 
  xsf (box number) (output frequency) "FILENAME"
```

**Examples:**
``` 
  xsf 1 100 "MyDump.xsf"
  xsf 1 100 "MyFolder/MyDump.xsf"
  xsf 1 100 "MyDump&.xsf"
```

Note: If the & character is used within a file name this is automatically replaced with the thread ID when running in parallel. This directs each thread to output to it's own trajectory file and is recommended when running in "embarrassingly parallel" mode