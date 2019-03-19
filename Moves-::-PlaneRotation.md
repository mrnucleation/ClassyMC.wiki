### Moves :: PlaneRotation

Elementary rotational move that moves an entire molecule randomly. This move randomly rotates a molecule along two of the principal axis at a given time (x-y, x-z, or y-z plane).  

This move with not change internal geometry of a molecule and thus can be used for both ridgid and flexible models.



**Create Block Format:**
```
  PlaneRotation (Relative Move Probability)
                            
```


## Modifiable Parameters


### MaxRotate

```
  modify move (moveID) MaxRotate (Distance in Angstroms)
                            
```

Sets the initial maximum rotation.  If TuneMax is set to false this number will remain unchanged throughout the simulation.  If TuneMax is set to true this number will by dynamically set. 

This value can not be set higher than the value pi since that will change the detailed balance condition. 


### TuneMax
```
  modify (moveID) tunemax (True/False)
                            
```

If set to true the program will attempt to automatically change the maximum displacement distance based on the acceptance rate. It will try this until either the dynamiclimit is reached or the target acceptance rate is met.  


### Dynamiclimit

```
  modify move (moveID) Dynamiclimit (Distance in Angstroms)
                            
```

Sets the maximum displacement limit that TuneMax will attempt.  It is recommended that this value be set to be smaller than the neighborlist cutoff so that neighborlist updates inbetween neighorlist rebuilds will not be needed. 

This value can not be set higher than the value pi since that will change the detailed balance condition. 


### DynamicTarget

```
  modify move (moveID) Dynamiclimit (Target Acceptance Rate)
                            
```

Sets the target acceptance rate that the TuneMax feature will attempt to reach.  For example if set to 50% the code will scale the Maximum Displacement until a 50% acceptance rate is reached. 


### UpdateFreq

```
  modify move (moveID) UpdateFreq (# of Cycles between updates)
                            
```

If TuneMax is set to True, the Max Rotational Angle will be tuned every N number of cycles as defined by this variable. Tuning too frequently can cause erratic results while doing it infrequently will may the TuneMax feature insignificant. 