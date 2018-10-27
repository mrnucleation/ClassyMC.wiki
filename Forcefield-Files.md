## Forcefield File

The forcefield file is not only where the atomic interaction equations are set.  It is also where the molecular information such as bond topology, angle information, etc. is defined. 

## File Format

The Classy Forcefield format is free form in the sense that white space is generally ignored.  Comments can be made using the # character.  Comments can be added to the end of a line containing actual input as well as used to tell Classy to ignore the entire line.  Commands are not case sensitive unless placed in quotation marks.  However, these are generally reserved for file paths. 

Each Classy Forcefield file must start with the line that specifies the number of molecule types to expect.

```
moleculetypes (number of types)
```

This may be changed to be less strict in later versions, but for now it is used by the code for allocation purposes. After the number of molecules has been set a series of commands can be called to begin defining various aspects of a given molecule's geometry. For example to define atom types for a TIP3P water model the command would be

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

Once the types have been defined we can now define the molecule topology.  So for the TIP3P water model we need to define 3 atoms (2 H and 1 O atoms), 2 bonds (2 H-O bonds), and 1 angle (H-O-H).  In addition we must define the **RegrowthType** command which is used to inform various swap algorithms how to create the coordinates for a newly created molecule.  The default is the "simple" classification which is used for molecules that have a single central atom and anywhere from 0 to 4 side atoms. (IE, Monoatomic species, H2O, CH4, CCl4, NH3, etc.)  Water falls into this category where the O is the central atom and the two H atoms are the side atoms.  Therefore this is sufficient for these purposes. 

```
molecule 1 #Define molecule type 1
  RegrowthType Simple

  atoms
   #AtomType
    1
    2
    2
  end_atoms

  bonds
   #BondType -  Member1 Member2
    1   1 2
    1   1 3
  end_bonds

  angles
   #AngleType -  Member1 Member2 Member3
    1    2 1 3
  end_angles
end_molecule
```

For a list of RegrowthTypes please see the corresponding page.  

That's it for the molecule definitions!  Next we must define the inter-molecular forcefield itself.  The type of forcefield is set using the **forcefieldtype** command block.  For a standard Lennard-Jones with Electrostatic interaction (12-6-1)  


```
forcefieldtype
  LJ_Q_Cut
end_forcefieldtype
```

Multiple forcefield types can be defined in this block and is used for hybrid forcefields, integration methods, or even different boxes can use different forcefields.  From here each forcefield's parameters can be defined using the **forcefield** block


```
forcefield 1
  LJRCut 15.5  #LJ Cut off distance
  QRCut 15.5   #Electrostatic Cut off distance
# type  epsilon     sigma          q     rmin
  1    76.62634    3.15066       -0.834   1.0 
  2    0.0         0.0            0.417   0.6 
end_forcefield
```

The specific parameters are dependent on the forcefield type so please see the page for the desired forcefield. 

The file can now be saved and imported into your main input script using the command

```
ForceField "TIP3PForcefield.clFF"
```

Which loads the specified forcefield file. 