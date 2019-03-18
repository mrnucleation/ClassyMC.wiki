## Create :: Constraint

This command applies a set of constraints that will be used during the simulation.  These constraints are move rejection criteria that can be used to force the simulation to sample system configurations or it can be used to create early rejection criteria for efficiency purposes.

For example one can apply a hard wall constraint that will reject any move that will take a particle beyond the specified distance.  

**Format:**
``` 
Create Constraint (Box Number) 
    (Constraint 1 Style)
    (Constraint 2 Style)
      ...
    (Constraint N Style)
End_Create
```

**Constraint Styles:**

* [DistanceCriteria](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-DistCriteria)
* [EnergyCeiling](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-EnergyCeiling)
* [EnergyFloor](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-EnergyFloor)
* [FreezeType](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-FreezeType)
* [HardWall](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-HardWall)
