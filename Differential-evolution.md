

The optimization algorithm used in SuPerRod is differential evolution, which is a method that optimizes a problem by iteratively trying to improve a candidate solution according to a given measure of quality. In this process, new generation with better fitting quality will be generated from the parent generation. Refer to Fig.7 for the workflow of differential evolution. Some basic concepts are listed here.
* 	Each generation is a container of vector, and each vector is a set of fit parameter values. Each vector corresponds to a FOM value, which determines the fitting quality. The population size is arbitrarily set. 
* 	To start with, the parent generation is created on a random basis. 
* 	Then each vector in the parent generation will be mutated by applying a mutation rule.  The pbase here is the vector with best fit quality, Km is a fit factor, ranging from 0 to 1, which determines the searching range. Pr1 and Pr2 are two vectors randomly selected from the parent generation.
* 	With this mutation step, we come up with the mutated generation. Now we apply a selection rule to each vector in the mutated generation to compute the trial generation. Here the Kr is the selection factor, ranging from 0 to 1, which defines the searching aggressiveness.  Rand is a random number from 0 to 1. 
* 	As the last step, we simply compare the FOM value of each vector in parent generation to that in the trial generation. The vector with better FOM will proceed to the next generation.
* 	We repeat the mutation and trial method on the new generation to come to next generation. This process will be repeated again and again until we arrive at the final generation. 
As you can see, the new generation always has a better FOM value than the old generation. That way, we get a better and better fit in differential evolution. This is basically how DE works.

***
![DE](https://github.com/jackey-qiu/DaFy/blob/master/Doc/tutorial/imgs/DE.png)
Figure 7. Differential evolution mechanism
