### Modify

The modify command is used for modifying an object's attributes.  For example this can be used to set the temperature of a simulation box, modify sampling parameters, change constraint variables, etc.

The variables being modified are unique to each object.

**Format:**
```
  Modify (object type) (object ID) (object specific commands)
```

For a list of specific commands that modify can be used for, please see each specific structure for it's own variable list. 

## Modifiable Object Types

* Analysis
* Box
* Move
* Sampling
* Trajectory
