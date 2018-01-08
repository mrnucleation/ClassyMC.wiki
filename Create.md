
***
### Create
***
The Create command is used to create objects such as simulation boxes, Monte Carlo moves, simulation quanity calculators, etc. 

The input for this command is given as a command block and must be closed by an accompanying "end_create" command.  

> Create (object type) 
>    (object style)
> End_Create

For example if the user wishes to create two simulation boxes where one box is a perfect cube and the other box is a standard ortho-normal box.  The input command would look like this:

> Create boxes
>    cube
>    ortho
> End_Create


This 