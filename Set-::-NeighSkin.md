### Set :: NeighSkin

This is current set as a placeholder variable for the default Neighbor Skin that is used in creating the Neighbor List Cutoff.

This can be overridden by manually setting the Neighborlist's cutoff distance. 

The total neighbor list cutoff radius that will be chosen is the forcefield's maximum rCut plus the value set here. 

**Format:**
```
  set NeighSkin (Neighbor Skin size in Angstroms)

```

**Example:**
```
  set NeighSkin 3.0
```