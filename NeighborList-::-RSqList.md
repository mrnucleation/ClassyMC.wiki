## NeighborList :: RSqList

The **NeighborList :: RSqList** object is an elementary neighbor list which constructs a Verlet list via a simple RSq evaluation (IE finding all atoms within the cutoff+neighskin radius)

By default energy calculations use the first neighbor list in a box's array. 

## Usage

```
   NeighList (box number) cellrsqlist (number of lists to create)
```


## Example

```
   NeighList 1 cellrsqlist 1
```

## Modifiable parameters

* ChemPotential
* Temperature
* Pressure
* BuildFreq