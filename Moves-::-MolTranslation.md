### Moves :: MolTranslation

Elementary translation move that moves an entire molecule randomly.  This move uses a uniform distribution.  

This move with not change internal geometry of a molecule and thus can be used for both ridgid and flexible models a



**Create Block Format:**
```
  MolTranslation (Relative Move Probability)
                            
```


## Modifiable Parameters

### TuneMax
```
  modify (moveID) tunemax (True/False)
                            
```

If set to true the program will attempt to automatically change the maximum displacement distance based on the acceptance rate. It will try this until either the dynamiclimit is reached or the target acceptance rate is met.  


### Dynamiclimit

```
  modify (moveID) tunemax (True/False)
                            
```

Sets the maximum displacement limit that TuneMax will attempt.  It is recommended that this value be set to be smaller than the neighborlist cutoff so that neighborlist updates inbetween neighorlist rebuilds will not be needed. 