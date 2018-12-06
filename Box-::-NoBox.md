## Box :: NoBox

The NoBox style of simulation box is an unbound simulation box.  This box only contains the coordinate arrays 

This style can be used in conjunction with the [Constraint::HardWall](https://github.com/mrnucleation/ClassyMC/wiki/Constraint-::-HardWall) to create hard walled boxes, cluster systems, or other systems where a boundary condition besides a standard periodic box condition is required.
arent 

## Parent Classes

1. BoxTemplate

## Coordinate File Format

```
boxtype nobox
```

## Modifiable parameters

* ChemPotential
* Temperature
* Pressure
* BuildFreq