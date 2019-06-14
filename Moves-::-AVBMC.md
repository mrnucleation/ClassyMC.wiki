### Moves :: AVBMC

The AVBMC move is the intra-box variant of the move created by Bin Chen et al. This is a biased swap move that increase the chances of creating and breaking bonded configurations by using a small volume around the molecules present in the system as a "target" location for a newly inserted molecule. 

This move type is suitable for both bulk and cluster simulations as it can be conformed to [Distance Criteria](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-DistCriteria).  For sparse bulk simulations it is suggested that the user still couple this move with addition swap move types that are suitable for low density simulations.



**Create Block Format:**
```
  AVBMC (Relative Move Probability)
                            
```


## Modifiable Parameters

### Radius
```
  modify (moveID) Radius (AVBMC Insertion Radius in Angstroms)
                            
```

This parameter sets the insertion radius that is used for the initial insertion point. In the literature, this is often set to a value slightly larger than the first neighbor shell's distance.  Setting this value too small will result in a high rejection rate.  As the size of the insertion radius approaches infinity the move begins to act similar to the [BasicSwap](https://github.com/mrnucleation/ClassyMC/wiki/Moves-::-BasicSwap) algorithm, but with far worse computational efficiency compared to the [BasicSwap](https://github.com/mrnucleation/ClassyMC/wiki/Moves-::-BasicSwap) move. 


### EnergyBias
```
  modify (moveID) EnergyBias (true/false)
                            
```

This parameter turns on the energy based selection on the deletion move. This will direct the algorithm to randomly select the neighboring particle such that the molecules with the highest energy have the best chance of being removed. This typically results in a higher acceptance rate for swap moves.  

However, this flag requires that the forcefield being used is able to generate an accurate atomic based energy table.

### References

["Improving the Efficiency of the Aggregation−Volume−Bias Monte Carlo Algorithm"](https://pubs.acs.org/doi/abs/10.1021/jp012209k) J. Phys. Chem. B (2001) 105 45 11275-11282; https://doi.org/10.1021/jp012209k
