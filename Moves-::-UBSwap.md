### Moves :: UBSwap

The UBSwap move is the inter-box variant of the created by Scott Wierzchowski and David A. Kofke.  This is a biased swap move that increase the chances of creating and breaking bonded configurations by using a small volume around the molecules present in the system as a "target" location for a newly inserted molecule. 

This move type is suitable for both bulk and cluster simulations as it can be conformed to [Distance Criteria](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-DistCriteria).  For sparse bulk simulations it is suggested that the user still couple this move with addition swap move types that are suitable for low density simulations.



**Create Block Format:**
```
  UBSwap (Relative Move Probability)
                            
```


## Modifiable Parameters

### Radius
```
  modify (moveID) Radius (UB Insertion Radius in Angstroms)
                            
```

This parameter sets the insertion radius that is used for the initial insertion point. In the literature, this is often set to a value slightly larger than the first neighbor shell's distance.  Setting this value too small will result in a high rejection rate.  As the size of the insertion radius approaches infinity the move begins to act similar to the [BasicSwap](https://github.com/mrnucleation/ClassyMC/wiki/Moves-::-BasicSwap) algorithm, but with far worse computational efficiency compared to the [BasicSwap](https://github.com/mrnucleation/ClassyMC/wiki/Moves-::-BasicSwap) move. 

### References

["A general-purpose biasing scheme for Monte Carlo simulation of associating fluids"](https://aip.scitation.org/doi/abs/10.1063/1.1369131) J. Chem. Phys. 114, 8752 (2001); https://doi.org/10.1063/1.1369131
