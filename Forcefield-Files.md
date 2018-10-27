## Forcefield File

The forcefield file is not only where the atomic interaction equations are set.  It is also where the molecular information such as bond topology, angle information, etc. is defined. 

## File Format

The Classy Forcefield format is free form in the sense that white space is generally ignored.  Comments can be made using the # character.  Comments can be added to the end of a line containing actual input as well as used to tell Classy to ignore the entire line.

Each Classy Forcefield file must start with the line that specifies the number of

```
moleculetypes (number of types)
```

This may be changed to be less strict in later versions, but for now it is used by the code for allocation purposes. After the number of molecules has been set a series of commands can be called to begin defining various aspects of a given molecule's geometry. For example to define atom types for water the command would be

```
atomdef
#  Element - Atomic Mass
  "H"  1.008
  "O"  16.00
end_atomdef
```
This must be given as a command block which is closed by the corresponding end_ command.  The code automatically determines the number of atom types from the number of non-empty lines specified. The user may also specify the units that various physical parameter are given in using the **units** command before opening a command block. For example to set the angle units to degrees the command would be
  
```
units angle deg
```

For a list of units types one can set see the units page for more info.  The define commands currently supported are

* AtomDef
* BondDef
* AngleDef

For details on what can be defined in each block please see the documentation for each define type. For the purposes of this page, let's assume one wishes to define the TIP3P water model which has 1 bond type (O-H) and 1 angle type (H-O-H)

```
bonddef
#  Bond Style - r_eq
  ridgid 0.9572
end_bonddef



AngleDef
#  Angle Style - theta_eq
  ridgid 104.52
End_AngleDef
```




```
molecule 1
  RegrowthType Simple

  atoms
    1
    2
    2
  end_atoms

  bonds
    1   1 2
    1   1 3
  end_bonds

  angles
    1    2 1 3
  end_angles
end_molecule
```