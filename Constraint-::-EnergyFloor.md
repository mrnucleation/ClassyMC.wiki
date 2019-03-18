### Constraint :: EnergyFloor

The EnergyFloor constraint prevents the simulation box from moving to a energy state that is lower than the specified energy. This enforcement can change statistical averages of the system and should not be used carelessly. Please make sure you know what you are doing before messing with this.

The input energies will use the same units that are defined by the [set energyunit](https://github.com/mrnucleation/ClassyMC/wiki/Set-::-EnergyUnits) command. 


**Format:**
```
  EnergyFloor (Energy Style) (Value)
```

**Example:**
```
  EnergyFloor mol -0.4
  EnergyFloor total -400.0
```

## Supported Styles

* total
* mol
* atom