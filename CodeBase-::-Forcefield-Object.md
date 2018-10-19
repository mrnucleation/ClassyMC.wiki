# CodeBase :: Forcefield Object

The forcefield object class as it's name suggests is the function which calculates the energy of a given configuration and passes that information. The root class for the forcefield type is called into your module via

```
  use Template_ForceField, only: ForceField
```

To create a valid forcefield class at a minimum the Constructor, DetailedECalc, DiffECalc, and ProcessIO functions must be created and working.  You must also set the function pointers to reference each of the functions for this specific class.

```
 type, extends(forcefield) :: YourTypeNameHere
    !Forcefield specific tables and variables go here.
    contains
      procedure, pass :: Constructor => !Your Forcefield's constructor
      procedure, pass :: DetailedECalc => !Your Forcefield's Detailed Energy Function
      procedure, pass :: DiffECalc => !Your Forcefield's Difference Energy Function
      procedure, pass :: ProcessIO => !Your Forcefield's Input/Output Processing Function
  end type
```

## Required Function and Subroutine Information

The Constructor class is used to allocate any tables or variables that are unique to this forcefield. This function takes no arguments and thus should be able to gather any information it needs through common module information (IE the information about molecule types and topology from Common_MolData.f90) or from it's own internal information. 
```
  subroutine Constructor(self)
    class(forcefield), intent(inout) :: self
```

The DetailedECalc function is called the beginning and end of the simulation to compute the initial and final energy of the system. This function should be designed to return the complete 

From here the user can write their forcefield. The only thing left to get it working with the code is to simply add it to the corresponding input file so that it can be created from a Classy input script.  For forcefields this would be located in Script_FieldType.f90

```
  Use MyForcefieldsModule, only: YourTypeNameHere


  case("my_new_awesome_forcefield")
     allocate( YourTypeNameHere :: EnergyCalculator(FFNum) % Method)
```

Please note in the 'case' block the string must be lower case. The string contained in the case statement is the command used to call your forcefield from the input script.  Now if someone were to write

```
forcefieldtype
  My_New_Awesome_Forcefield
end_forcefieldtype
```

It would create your forcefield function and run the code contained within it.  That's it!  

For a list of required functions for a given object type, please see the subsections of the wiki that go into detail. 