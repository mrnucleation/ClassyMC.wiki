### SamplingType :: UmbrellaWHAM

The UmbrellaWHAM sampling method uses a combined Umbrella Sampling/Weighted Histogram Analysis approach to compute the free energy along a given set of reaction coordinates.  The method works by biasing the sampling along the specified reaction coordinate with the goal of eventually creating a "flat histogram".  At each iteration, the histogram information is collected across each simulation thread and used to systematically adjust the biasing potential.  With adequate sampling the biasing potential will converge to the exact free energy.


**Format:**
```
  SamplingType UmbrellaWHAM
```

In addition to the sampling keyword several variables must be set in order to use this method properly. 

## Modifiable parameters

* analysis
* biasvariables
* bounds
* reference
* whamfreq