[PageOutline(1-3)](PageOutline(1-3) "wikilink")

Workflow model-building-cycle
=============================

*From the work of Joke Blom, October 29th 2012*

Aim
---

To extract as much and as much reliable information from the available data. Therefore it is required to integrate the processes in the modeling cycle To prevent an illusion of exactness that can result from performing the individual steps without taking into account the \`errors’ made in previous steps

The workflow should describe for all steps the input, the possible tools/methods to perform the step , and the output. The first steps (in black) are (supposedly?) performed by the experimental partners, the steps in red will be in the \`pipeline’ to be created by COSMO. The last 2 modules (gSA and UQ) can be used anywhere in the pipeline. The model validation, discrimination, and OED steps will be initially(?) MLE /FIM based. All steps in the workflow should be well-documented such that necessary information for subsequent steps can be easily obtained. This documentation should be available at the benchmark-site.

Workflow steps
--------------

### 1. Data extraction

*Data preprocessing.* This contains e.g. the mapping of a Drosophila embryo on the "standard" embryo, but also the transformation from the raw data to "clean" data-values like expression levels or copy numbers, and the removal of outliers.

*Error structure of the data.* This includes device errors, conversion errors, and sample errors. NB Assuming a normal error distribution for the device, a straight-forward carry-over to the error distribution in the model observable will often result in non-normal and even unusable results.

#### IN

1. Raw data

#### OUT

a. Cleaned Individual data points with error distribution b. Description raw to clean data (error sources, transformations)

* * * * *

### 2. Exploratory data analysis

#### IN

1. Clean data (1a)

#### OUT

a. model hypotheses b. Observables c. data & error distributions for observables

* * * * *

### 3. Biological / theoretical model

#### IN

1. Hypotheses from literature and exploratory data analysis (2a) 2. Observables (2b) 3. Assumptions

#### OUT

a. Mathematical model, state variables, input/control, parameters b. Restrictions to state variables, input/control, parameters c. Metric distance data - model d. Computational model (verified)

* * * * *

### 4. A priori identifiability analysis

#### IN

1. Observables (2b) 2. Mathematical model (3a) 3. Restrictions ? (3b)

#### TOOLS

[wiki:Resources/Tools/AMIGO AMIGO], [wiki:Resources/Tools/COPASI COPASI]

#### OUT

a. Reformulation of model, restrictions, assumptions

* * * * *

### 5. Fitting / Parameter estimation

#### IN

1. (part of) data (2c) 2. Computational model (3d) 3. Metric (3c)

#### TOOLS

[wiki:Resources/Tools/AMIGO AMIGO], [wiki:Resources/Tools/COPASI COPASI]

#### OUT

a. Parameter vector corresponding to minimum

* * * * *

### 6. A posteriori identifiability analysis

#### IN

1. Parameters (5a) 2. Metric (3c) 3. Computational model (3d) 4. Data (5.1)

#### TOOLS

[wiki:Resources/Tools/AMIGO AMIGO]

#### OUT

a. FIM matrix, (in)dependent confidence intervals, correlation matrix

* * * * *

### 7. Model validation

#### IN

1. Data (2c) 2. Computational model (3d) 3. Parameters (5a) 4. Metric (3c) 5. Validation criteria

#### TOOLS

Resampling strategies (who?)

#### OUT

1. Model acceptability

* * * * *

### 8. Model discrimination

#### IN (for all models)

1. Data (2c) 2. Computational model (3d) 3. Parameters (5a) 4. Metric (3c) 5. Ranking criteria

#### TOOLS

…

#### OUT

a. Model ranking

* * * * *

### 9. OED

#### IN

1. Computational model (3d) 2. Parameters (5a) 3. Metric (3c) 4. Experimentlist to choose from 5. OED criteria

#### TOOLS

[wiki:Resources/Tools/AMIGO AMIGO]

#### OUT

a. Experiment ranking

* * * * *

### 10. Global sensitivity analysis

#### IN

1. Computational model (3d) 2. Parameterinterval / distribution 3. Restrictions (3b) 4. Observables/gSA variables 5. Wishlist (parameter ranking, Sobol indices)

#### TOOLS

[wiki:Resources/Tools/AMIGO AMIGO]

#### OUT

a. Answers wishlist

* * * * *

### 11. Uncertainty quantification

#### IN

1. Computational model (3d) 2. Parameterdistributions (or mean, variance, correlations, …) (6a) 3. Restrictions (3b) 4. Observables/UQ variables 5. Wishlist (mean, var, skewness, distribution, Sobol indices)

#### TOOLS

PCE \`MC’ sampling?

#### OUT

a. Answers wishlist b. PCE coefficients

