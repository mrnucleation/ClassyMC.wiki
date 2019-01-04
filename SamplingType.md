### SamplingType

The SamplingType command controls the style of simulation to be performed.  This variable allows one to switch between traditional MMC sampling (IE Metropolis based sampling) or to choose one of several other acceptance rules or sampling methods.  

This must be set by the user.  It is recommended to use Metropolis as a default. 

**Format:**
```
  SamplingType (Sampling Style)
```

## Sampling Styles

* [AcceptAll](https://github.com/mrnucleation/ClassyMC/wiki/SamplingType-::-AcceptAll)
* [AcceptNone](https://github.com/mrnucleation/ClassyMC/wiki/SamplingType-::-AcceptNone)
* [Metropolis](https://github.com/mrnucleation/ClassyMC/wiki/SamplingType-::-Metropolis)
* [Min](https://github.com/mrnucleation/ClassyMC/wiki/SamplingType-::-Min)
* Umbrella
* [UmbrellaWHAM](https://github.com/mrnucleation/ClassyMC/wiki/SamplingType-::-UmbrellaWHAM)