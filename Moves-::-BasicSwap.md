### Moves :: BasicSwap

Elementary grand canonical ensemble swap move.  Attempts insertion by randomly choosing an insertion point uniformly on the volume space.  Attempts removal by uniformly picking a molecule in the system and attemping removal.

This move typically has a low acceptance rate in dense systems and may perform better if accompanied by a more advanced swapping scheme. 



**Note:** This move type can not be used in a system that does not have a well defined simulation box.

**Note:** The RegrowthType object in the forcefield file must be defined to use this. 


**Create Block Format:**
```
  BasicSwap (Relative Move Probability)
                            
```


## Modifiable Parameters

(none)