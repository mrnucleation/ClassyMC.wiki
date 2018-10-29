Welcome to the Classy wiki!

This code was developed at Argonne National Laboratory as a general purpose Molecular Monte Carlo (MMC) code. MMC is a powerful sampling technique for molecular systems that is capable of sampling equilibrium phenomena in classical molecular systems. MMC naturally compliments traditional Molecular Dynamics (MD) simulations in that one can bias the system to sample steady state properties that occur far too slow for current MD algorithms to sample while at the same time retaining the correct statistical properties.  

While MMC has amazing strengths, one problem that has existed for a long time is that there has been a general lack of customizable MMC engines. While code bases have existed for specific problems and types of systems, they are generally geared toward the type of problem that the original author set out to solve.  

The goal was to create a code that makes it easy for the user to integrate their own MC moves and computational techniques so that the user could take full advantage of the wide library of stochastic sampling algorithms that the greater scientific community has created over time. 


This code is open source and may be used freely so long as any published work that makes use of this code gives a proper citation.  

**Note:** This wiki and the code itself are still under construction. 

Topics:

1. [Script Interface and how to use ClassyMC](https://github.com/mrnucleation/ClassyMC/wiki/Script-Interface-and-Running-a-Simulation)
2. [Commands](https://github.com/mrnucleation/ClassyMC/wiki/Commands)
3. [Code Base and how to expand ClassyMC's functionality](https://github.com/mrnucleation/ClassyMC/wiki/CodeBase-::-How-to-Add-New-Forcefields,-Move-Types,-or-other-Features-to-Classy)