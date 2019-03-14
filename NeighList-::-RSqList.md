## NeighList :: RSqList

The **NeighborList :: RSqList** object is an elementary neighbor list which constructs a Verlet list via a simple RSq evaluation (IE finding all atoms within the cutoff+neighskin radius).  This list is ok for small systems, but tends to become very slow for larger system.  

By default energy calculations use the first neighbor list in a box's array. 

## Usage

```
   NeighList (box number) rsqlist (number of lists to create)
```


## Example

```
   NeighList 1 rsqlist 1
```

## Modifiable parameters

* rCut