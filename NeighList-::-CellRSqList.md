## NeighList :: CellRSqList

The **NeighList :: CellRSqList** object produces the same neighbor list as the [NeighList::RSqList](https://github.com/mrnucleation/ClassyMC/wiki/NeighList-::-RSqList) object, but instead of building it by a direct RSq computation it instead constructs a Cell List which then used to construct the RSq list.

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

* rCut