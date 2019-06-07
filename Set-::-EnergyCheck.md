### Set :: EnergyCheck

Sets the simulation code to periodically recompute the system energy from scratch and throws an error if there is a large discrepancy between the cumulative energy and the from scratch recalculated energy. 

By default this is turned off as it slows down the simulation.

**Format:**
```
  set EnergyCheck (Check Frequency in Number of Cycles)
```