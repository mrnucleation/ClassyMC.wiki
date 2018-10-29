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

### Constructor

The Constructor class is used to allocate any tables or variables that are unique to this forcefield. This function takes no arguments and thus should be able to gather any information it needs through common module information (IE the information about molecule types and topology from Common_MolData.f90) or from it's own internal information.  The required subroutine header
```
  subroutine Constructor(self)
    class(YourClassTypeHere), intent(inout) :: self
```

### DetailedECalc

The DetailedECalc function is called at the beginning and end of the simulation to compute the initial and final energy of the system. This function should be designed to return the complete energy of the system

```
  subroutine DetailedECalc(self, curbox, E_T, accept)
    implicit none
    class(forcefield), intent(inout) :: self
    class(simBox), intent(inout) :: curbox
    real(dp), intent(inout) :: E_T
    logical, intent(out) :: accept
```

### DiffECalc

The DiffECalc routine is the one called in the middle of the simulation to get the difference in energy between the current state of the system and the state of the system after the proposed move. The subroutine

```
  subroutine DiffECalc(self, curbox, disp, tempList, tempNNei, E_Diff, accept)
    implicit none
    class(forcefield), intent(inout) :: self
    class(simBox), intent(inout) :: curbox  <-The Simulation Box Class that 
    class(Perturbation), intent(in) :: disp(:) <-Perturbation passed in from the MC Move
    integer, intent(in) :: tempList(:,:), tempNNei(:) <-Temporary Neighbor Lists for large changes in the system
    real(dp), intent(inOut) :: E_Diff 
    logical, intent(out) :: accept  <--Accept/Reject flag.  Can be used for early rejection schemes.
```
It is recommended that this function is streamlined and optimized since this is typically one of the most computationally expensive parts of the code. Since different moves will pass different Perturbation types this function must be able to handle a different perturbation type in order to work with the full Classy Library of moves.  An example of a way to handle the perturbation type is found in the LJ_Cut pair style file.
```
    select type(disp)
      class is(Displacement)
         call self % ShiftECalc_Single(curbox, disp, E_Diff, accept)

      class is(Addition)
!         write(*,*) size(tempList)
         call self % NewECalc(curbox, disp, tempList, tempNNei, E_Diff, accept)

      class is(Deletion)
         call self % OldECalc(curbox, disp, E_Diff)

      class default
        write(*,*) "Unknown Perturbation Type Encountered by the LJ_Cut Pair Style."
    end select
```

This scheme passes the perturbation based on class to dedicated functions which are designed to optimally compute the energy difference for a given perturbation type.  While this is not required, it is encouraged whenever possible.  

### ProcessIO

The ProcessIO handles input passed into the function from the Forcefield blocks in the input script.  This is used to assign forcefield parameters
```
  subroutine ProcessIO(self, line)
    use Input_Format, only: maxLineLen
    implicit none
    class(forcefield), intent(inout) :: self
    character(len=maxLineLen), intent(in) :: line
```

IO can be handled using the library of string manipulation functions provided with Classy. 

### Prologue (Optional)

The Prologue function is intrinsic to all object types within the Classy code base.  This function is called at the start of the simulation and can be used to export information from this module to the screen or perform pre-simulation analysis

```
  subroutine Prologue(self)
    class(YourClassTypeHere), intent(inout) :: self
```

### Epilogue (Optional)

The Epilogue function is intrinsic to all object types within the Classy code base.  This function is called at the end of the simulation and can be used to export information from this module to the screen or perform post-simulation analysis
```
  subroutine Prologue(self)
    class(YourClassTypeHere), intent(inout) :: self
```

## Adding the new forcefield to Script_FieldType.f90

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