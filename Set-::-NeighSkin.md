### Set :: NeighSkin

This is current set as a placeholder variable for the default Neighbor Skin that is used in creating the Neighbor List Cutoff. The total neighbor list cutoff radius that will be chosen is the forcefield's maximum rCut plus the value set here. 

This can be overridden by manually setting the Neighborlist's cutoff distance. Please see the appropriate neighbor list function for details. 


**Format:**
```
  set NeighSkin (Neighbor Skin size in Angstroms)

```

**Example:**
```
  set NeighSkin 3.0
```