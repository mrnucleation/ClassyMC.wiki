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

["Improved Monte Carlo Scheme for Efficient Particle Transfer in Heterogeneous Systems in the Grand Canonical Ensemble: Application to Vapor–Liquid Nucleation"](https://pubs.acs.org/doi/abs/10.1021/acs.jctc.5b00466)  J. Chem. Theory Comput., 2015, 11 (9), pp 4023–4032
DOI: 10.1021/acs.jctc.5b00466

["Simulating Vapor−Liquid Nucleation of Water:  A Combined Histogram-Reweighting and Aggregation-Volume-Bias Monte Carlo Investigation for Fixed-Charge and Polarizable Models"](https://pubs.acs.org/doi/abs/10.1021/jp0463722) J. Phys. Chem. A, 2005, 109 (6), pp 1137–1145
DOI: 10.1021/jp0463722