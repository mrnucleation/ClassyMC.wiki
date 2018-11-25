### SamplingType :: AcceptAll

As the name suggests, this sampling method accepts every move that reaches the final accept/reject step.  This will not accept moves that are rejected by [Constraints](https://github.com/mrnucleation/ClassyMC/wiki/Constraint) or other early rejection criteria used by a given move.  Thus it can be used to generate purely random configurations that meet the given constraints for a wide variety of purposes. 

For example one can use this in conjunction with [Constraint::DistanceCriteria](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-DistCriteria) to generate cluster configuration for forcefield training purposes.  

**Format:**
```
  SamplingType AcceptAll
```

## Modifiable parameters

(None)