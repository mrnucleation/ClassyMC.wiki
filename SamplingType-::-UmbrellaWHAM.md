### SamplingType :: UmbrellaWHAM

The UmbrellaWHAM sampling method uses a combined Umbrella Sampling/Weighted Histogram Analysis approach to compute the free energy along a given set of reaction coordinates.  The method works by biasing the sampling along the specified reaction coordinate with the goal of eventually creating a "flat histogram".  At each iteration, the histogram information is collected across each simulation thread and used to systematically adjust the biasing potential.  With adequate sampling the biasing potential will converge to the exact free energy.


**Format:**
```
  SamplingType UmbrellaWHAM
```

In addition to the sampling keyword several modify commands must be used in order to use this method properly. 

```
  modify Sampling biasvariables 1 #Number of Biasing Variables
  modify Sampling analysis 1 2 #Assigns biasing variable 1 to get information from Analysis Module 2
  modify Sampling bounds 1 9 1.0 10.0 #Format: (Bias Variable) (# Bins) (Var Min) (Var Max)
  modify Sampling reference 1.0 # Reference bin. Defined to have DG=0.0 and all other bins are relative to this bin
  modify Sampling whamfreq 100000 #Update frequency. Setting this too small can cause sampling issues.  
```

The code automatically outputs the Biasing Potential, WHAM estimate, and histogram information.  Both the Biasing Potential and WHAM estimate should equal the true free energy.  However, in practice the Biasing Potential gives a better estimate initial sampling while the WHAM does better when the biasing potential is nearly converged. 

## Modifiable parameters

* analysis
* biasvariables
* bounds
* reference
* whamfreq