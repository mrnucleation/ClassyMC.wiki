### Analysis :: DensityOfStates

Collects an energy histogram of a specified simulation box and outputs it to a file. 

Currently does not support separating histograms by system size. The input energies will use the same units that are defined by the [set energyunit](https://github.com/mrnucleation/ClassyMC/wiki/Set-::-EnergyUnits) command. 

**Format:**
```
  DensityOfStates (Box Number) (Energy Min) (Energy Max) (Number of Bins) (FileName)
                            
```

**Examples:**
```
  DensityOfStates 1 -0.4 -0.3 1000 "dos.dat"
  DensityOfStates 1 -0.4 -0.3 1000 "dos&.dat"
```

## Special Note

If the & symbol is used in the file name the symbol will be replaced by the thread number when running in parallel.  If ran in parallel, but no & is given block average will be collected across all the threads and dumped into a single file.  This means the simulation threads will pause till all threads reach the block average. If you wish for all threads to be ran independently then it is recommended the & symbol be inserted in the filename. 