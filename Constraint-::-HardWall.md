### Constraint :: HardWall

The HardWall constraint as it's name suggests creates a physical barrier that prevents a given molecule from crossing.  Any move which will take a particle beyond this barrier will automatically be rejected. This can be used to create non-periodic boundary conditions, constrain a single type of molecule to a region, or other similar features. 

**Format:**
```
  HardWall (x, y, or z) (low bound) (high bound) 
```

**Example:**
```
 HardWall x -1.0 1.0 y 2.0 3.0 z 3.0 4.0
 HardWall x -1.0 1.0 
 HardWall y -1.0 1.0
```

## Modifiable parameters

(None)