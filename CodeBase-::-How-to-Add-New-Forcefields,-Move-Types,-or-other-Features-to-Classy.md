Classy was designed in an object oriented manner in make it easier for users to incorporate their own forcefields, Monte Carlo Moves, Sampling Methods, and other common.  The code has streamlined the insertion points such that the user only needs to worry about designing the submodule of interest.

To begin writing a module,  the user needs to import the base template for the type of module (I.E. MC Move, Forcefield, etc.) they are creating. This is simply done by using the "extend" flag when defining the type. For example for a new Forcefield one would use these lines

`
  use Template_ForceField, only: ForceField
  type, extends(forcefield) :: !Your Forcefield Name Here
`

Next the user must write the 
`
   procedure, pass :: Constructor => Constructor_LJ_Cut
   procedure, pass :: DetailedECalc => Detailed_LJ_Cut
   procedure, pass :: DiffECalc => DiffECalc_LJ_Cut
`