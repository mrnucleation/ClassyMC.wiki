### Constraint :: DistCriteria

The DistCriteria constraint enforces a Stillinger distance criteria to a group of molecules in the system.  This is a forced clustering criteria used to sample things such as nucleation free energy barriers. It is done by ensuring property connectivity of the cluster.  

The Aggregation-Volume-Bias Monte Carlo approach for cluster sampling requires a criteria such as this to properly operate. 

**Format:**
```
  DistCriteria (Molecule Type) (Distance Cutoff) (NeighborList to Use)
```

**Example:**
```
  DistCriteria 1 1.5 1
```

## Modifiable parameters

(None)

## References