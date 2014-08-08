Systems biology model building cycle
=============================

_From the work of Joke Blom, October 29th 2012_

Aim
---
* To extract as much and as much reliable information from the available data. Therefore it is required to integrate the processes in the modeling cycle.
* To prevent an illusion of exactness that can result from performing the individual steps without taking into account the 'errors' made in previous steps.

The workflow should describe for all steps the input, the possible tools / methods to perform the step, and the output. The first steps are performed by the experimental partners, the _emphasized steps_ will be in the 'pipeline' to be created by CoSMo. The last 2 modules (gSA and UQ) can be used anywhere in the pipeline. The model validation, discrimination, and OED steps will be initially MLE (Maximum Likelihood Estimation) / FIM (Fisher Information Matrix) based. All steps in the workflow should be well-documented such that necessary information for subsequent steps can be easily obtained. This documentation should be available at the benchmark-site.

Workflow steps
--------------

### 1. Data extraction
**Data preprocessing**. This contains e.g. the mapping of a Drosophila embryo on the "standard" embryo, but also the transformation from the raw data to "clean" data-values like expression levels or copy numbers, and the removal of outliers.

**Error structure of the data**. This includes device errors, conversion errors, and sample errors. NB Assuming a normal error distribution for the device, a straight-forward carry-over to the error distribution in the model observable will often result in non-normal and even unusable results.

#### IN
1. Raw data

#### OUT
a. Cleaned Individual data points with error distribution
b. Description raw to clean data (error sources, transformations)

* * * * *

### 2. Exploratory data analysis

#### IN
1. Clean data (1a)

#### OUT
a. model hypotheses 
b. Observables 
c. data & error distributions for observables

* * * * *

### 3. Biological / theoretical model

#### IN
1. Hypotheses from literature and exploratory data analysis (2a) 
2. Observables (2b) 
3. Assumptions

#### OUT
a. Mathematical model, state variables, input/control, parameters 
b. Restrictions to state variables, input/control, parameters 
c. Metric distance data - model 
d. Computational model (verified)

* * * * *

### 4. _A priori identifiability analysis_

#### IN
1. Observables (2b) 
2. Mathematical model (3a) 
3. Restrictions ? (3b)

#### TOOLS
[AMIGO](http://www.iim.csic.es/~amigo/)

#### OUT
a. Reformulation of model, restrictions, assumptions

* * * * *

### 5. _Fitting / Parameter estimation_

#### IN
1. (part of) data (2c) 
2. Computational model (3d) 
3. Metric (3c)

#### TOOLS
[AMIGO](http://www.iim.csic.es/~amigo/), [COPASI](http://www.copasi.org/tiki-view_articles.php)

#### OUT
a. Parameter vector corresponding to minimum

* * * * *

### 6. _A posteriori identifiability analysis_

#### IN
1. Parameters (5a)
2. Metric (3c)
3. Computational model (3d)
4. Data (5.1)

#### TOOLS
[AMIGO](http://www.iim.csic.es/~amigo/)

#### OUT
a. FIM matrix, (in)dependent confidence intervals, correlation matrix

* * * * *

### 7. _Model validation_

#### IN
1. Data (2c) 
2. Computational model (3d) 
3. Parameters (5a) 
4. Metric (3c) 
5. Validation criteria

#### TOOLS
Resampling strategies

#### OUT
1. Model acceptability

* * * * *

### 8. _Model discrimination_

#### IN (for all models)
1. Data (2c) 
2. Computational model (3d) 
3. Parameters (5a) 
4. Metric (3c) 
5. Ranking criteria

#### TOOLS
…

#### OUT
a. Model ranking

* * * * *

### 9. _OED_

#### IN
1. Computational model (3d) 
2. Parameters (5a) 
3. Metric (3c) 
4. Experiment list to choose from 
5. OED criteria

#### TOOLS
[AMIGO](http://www.iim.csic.es/~amigo/)

#### OUT
a. Experiment ranking

* * * * *

### 10. _Global sensitivity analysis_

#### IN
1. Computational model (3d) 
2. Parameterinterval / distribution 
3. Restrictions (3b) 
4. Observables/gSA variables 
5. Wishlist (parameter ranking, Sobol indices)

#### TOOLS
[AMIGO](http://www.iim.csic.es/~amigo/)

#### OUT
a. Answers wishlist

* * * * *

### 11. _Uncertainty quantification_

#### IN
1. Computational model (3d) 
2. Parameterdistributions (or mean, variance, correlations, …) (6a) 
3. Restrictions (3b) 
4. Observables/UQ variables 
5. Wishlist (mean, var, skewness, distribution, Sobol indices)

#### TOOLS
PCE 'MC' sampling?

#### OUT
a. Answers wishlist
b. PCE coefficients
