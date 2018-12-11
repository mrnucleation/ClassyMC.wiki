# Forcefield :: HardSphere

Basic HardSphere model. 

THis eff


**Forcefield Create Format:**
```
  HardSphere 
                            
```

**Forcefield Definition Block Format:**
```
  (Atom Type) (r-Minimum value) 
   -- or --
  (Atom Type1) (Atom Type2) (r-Minimum value)                             
```


**Forcefield Definition Example:**
```
forcefield 1
  1 1  0.5 
  1 2  1.0 
  2 2  1.5 
end_forcefield                           
```
