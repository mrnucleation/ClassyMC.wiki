# CodeBase :: Sampling Object

The Sampling object class controls the acceptance rule which governors the simulation. This is the class which the Metropolis and Umbrella Sampling acceptance rules are derived from.  To create a new sampling method

```
  use Template_AcceptRule, only: AcceptRule
```

To create a valid sampling class at a minimum the MakeDecision and ProcessIO functions must be created and working.  You must also set the function pointers to reference each of the functions for this specific class.

```
 type, extends(AcceptRule) :: YourTypeNameHere
    !Accept specific tables and variables go here.
    contains
       procedure, pass :: MakeDecision => 
       procedure, pass :: Maintenance => 
       procedure, pass :: ProcessIO => 
  end type
```

## Required and Optional Subroutine Information


### MakeDecision

The MakeDecision function is called after each Monte Carlo move to determine if a given move is to be accepted or rejected.  

```
  function MakeDecision(self, trialBox, E_Diff, inProb, disp) result(accept)
    implicit none
    class(YourTypeNameHere), intent(inout) :: self
    class(SimBox), intent(in) :: trialBox 
    class(Perturbation), intent(in) :: disp(:)
    real(dp), intent(in) :: E_Diff, inProb
    logical :: accept
```

E_Diff is the energy difference associated with the move, inProb is the generation probability passed in by the move,  disp contains the Perturbation information, trialBox is the simulation box information, and accept is a logical flag returned to the move which accepts the move if true or rejects the move if false.


### UpdateStatistics (Optional)

The UpdateStatistics subroutine is not required for all types of sampling, but for types that require information to be tabulated (IE the [UmbrellaWHAM](https://github.com/mrnucleation/ClassyMC/wiki/SamplingType-::-UmbrellaWHAM) method requires a histogram of the number of times a given bin has been sampling) this function is used to keep track of these statistics.  This function is called after every move.

```
  subroutine UpdateStatistics(self, accept)
    use Template_SimBox, only: SimBox
    implicit none
    class(YourTypeNameHere), intent(inout) :: self
    logical, intent(in) :: accept
```

In this context the accept flag is passed into the function and tells the subroutine if the last Monte Carlo move has been accepted or rejected. From this the function decides how it will update it's information.

### ProcessIO

The ProcessIO handles input passed into the function from the Modify command in the input script.  This is used to assign parameters or other information via the input script.

```
  subroutine ProcessIO(self, line, lineStat)
    use Input_Format, only: maxLineLen
    implicit none
    class(YourTypeNameHere), intent(inout) :: self
    integer, intent(out) :: lineStat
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

## Adding the new forcefield to Script_Sampling.f90

```
  Use MySamplingModule, only: YourTypeNameHere


      case("YourFastSamplingMethod")
        allocate( YourTypeNameHere :: sampling)
```

Please note in the 'case' block the string must be lower case. The string contained in the case statement is the command used to call your forcefield from the input script.  Now if someone were to write

```
 Sampling YourFastSamplingMethod
```

It would create your sampling function and run the code contained within it.  That's it!  