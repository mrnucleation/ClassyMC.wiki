# Forcefield :: LJ_Shift

A Monte Carlo implimentation of a basic Lennard-Jones model using a spherical cut and shift scheme.  This can be used to create non-polar molecules as well as nobel-gas like system. 

**Forcefield Create Format:**
```
  LJ_Shift 
                            
```

## Force Field Parameters

* Episilon
* Sigma
* R-Min 


**Forcefield Definition Block Format:**
```
  (Atom Type) (Epsilon) (Sigma) (r-Minimum value) 
   -- or --
  (Atom Type1) (Atom Type2)  (Epsilon) (Sigma) (r-Minimum value)                             
```


**Forcefield Definition Example:**
```
forcefield 1
  1  1.0 1.0 0.5 
  2  1.5 2.0 0.5
end_forcefield                           
```

```
forcefield 1
  1 1  1.0 1.0 0.5 
  1 2  1.0 1.5 0.5
  2 2  1.5 2.0 0.5
end_forcefield                           
```

If two atom types are given this will set only this single pair interaction to this value where as if only one type is given all pair interactions with this type will be set using the Lorentz-Berthlot mixing rules.