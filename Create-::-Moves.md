## Create :: Moves

This command generates the Monte Carlo Moves to be used for this given simulation. The user may generate as many boxes as they wish. In addition to the type of move, the user must specify the move selection probabilities.  These probabilities are automatically normalized and as such the user may specify them in either a relative format (IE Move 1 Prob = 2 and Move 2 Prob = 1  implies a 2 to 1 ratio for move 1) or in either a decimal or percentage format ( Move 1 Prob = 80.0 and Move 2 Prob = 20.0 implies 80% of the moves are move type 1)

Move specific parameters can be set using the **modify** command

**Format:**
``` 
Create Moves 
    (Moves 1 Style) (Move 1 Selection Prob)
    (Moves 2 Style) (Move 2 Selection Prob)
      ...
    (Moves N Style) (Move N Selection Prob)
End_Create
```

**Move Styles:**

* [NoBox](https://github.com/mrnucleation/ClassyMC/wiki/Box-::-NoBox)
* [Cube](https://github.com/mrnucleation/ClassyMC/wiki/Box-::-Cube)
* [Ortho](https://github.com/mrnucleation/ClassyMC/wiki/Box-::-Ortho)
* Triclinic
* [FromFile](https://github.com/mrnucleation/ClassyMC/wiki/Box-::-FromFile)