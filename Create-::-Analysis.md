## Create :: Analysis

The analysis class of objects is used to calculate and compute a wide variety of properties during the course of the simulation.  This can also be used for computation of reaction coordinates to use during biased sampling. 

**Format:**
``` 
Create Analysis 
    (Analysis 1 Style)
    (Analysis 2 Style)
      ...
    (Analysis N Style)
End_Create
```

**Analysis Styles:**

* [BlockAverage](https://github.com/mrnucleation/ClassyMC/wiki/Analysis-::-BlockAverage)
* [ClusterSize](https://github.com/mrnucleation/ClassyMC/wiki/Analysis-::-ClusterSize)
* [RDF](https://github.com/mrnucleation/ClassyMC/wiki/Analysis-::-RDF)
* [ThermoAverage](https://github.com/mrnucleation/ClassyMC/wiki/Analysis-::-ThermoAverage)