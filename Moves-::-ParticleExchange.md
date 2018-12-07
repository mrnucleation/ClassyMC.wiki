### Moves :: ParticleExchange

A MultiBox variant of the [BasicSwap](https://github.com/mrnucleation/ClassyMC/wiki/Moves-::-BasicSwap) algorithm designed for multibox ensembles such as the Gibbs Ensemble. Attempts insertion by randomly choosing an insertion point uniformly on the volume space.  Attempts removal by uniformly picking a molecule in the system and attempting removal.




**Note:** The RegrowthType object in the forcefield file must be defined to use this. 


**Create Block Format:**
```
  ParticleExchange (Relative Move Probability)
                            
```


## Modifiable Parameters

(none)