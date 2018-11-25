### SamplingType :: AcceptAll

As the name suggests, this sampling method accepts every move that reaches the final accept/reject step.  This will not accept moves that are rejected by [Constraints](https://github.com/mrnucleation/ClassyMC/wiki/Constraint) or other early rejection criteria used by a given move.  Thus it can be used to generate purely random configurations for a wide variety of purposes. 

**Format:**
```
  SamplingType AcceptAll
```

## Modifiable parameters

(None)