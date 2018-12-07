### Moves :: ParticleExchange

A MultiBox variant of the [BasicSwap](https://github.com/mrnucleation/ClassyMC/wiki/Moves-::-BasicSwap) algorithm designed for ensembles such as the Gibbs Ensemble. Attempts insertion by randomly choosing an insertion point uniformly on the target box's volume space.  Attempts removal by uniformly picking a molecule in the system and attempting removal.

This move conserves the total number of molecules between two or more boxes.



**Note:** The RegrowthType object in the forcefield file must be defined to use this. 


**Create Block Format:**
```
  ParticleExchange (Relative Move Probability)
                            
```


## Modifiable Parameters

(none)