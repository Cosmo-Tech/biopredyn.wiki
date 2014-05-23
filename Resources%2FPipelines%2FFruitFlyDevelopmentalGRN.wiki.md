Animal developmental gene regulatory networks
=============================================

Focus group
-----------

-   CRG
-   UvA
-   CWI

* * * * *

Data formats
------------

-   Expression data for several drosophila segmentation genes and gap genes (protein expression and mRNA expression)

### Questions

-   Standard format for each data type?

\> Yogi: We have our own data format since SBML still does not deal very well with arrays required for the description of spatial data/model output.

-   Do data processing steps need to be included in the pipeline(s)?

\> Yogi: Not at this point. Data and input files for the optimizer provide integrated time-series of expression data, based on data sets of hundreds of embryos (we try to achieve at least 10 embryos per gene product and time class). Data consist of mean concentrations and standard deviations.

* * * * *

Tools
-----

\> Yogi:

-   We have custom code for simulation of the model equations, and for optimization. Both parts of the code are reasonably modular, but the code represents and integrated whole. Two versions of the code implement parallel Lam Simulated Annealing (pLSA) and an parallel island-based Evolution Strategy (piES). The piES code also includes a local optimization step based on the Nelder-Mead simplex method. This code is written in C/C++.
-   We have several visualization and analysis scripts (mostly written in Python) that will be available upon request.
-   An additional version of the code implementing the delay-linear model of translation described in the benchmark problems was written by Kolja Becker. It is available upon request.

* * * * *

Process
-------

### Questions

-   Detailed process(es)?

\> Yogi:

`1. model validation (parameter estimation, global non-linear optimization)`
`2. model simulation (numerical solvers, hybrid structure of the model)`
`3. a posteriori parameter identifiability analysis (code to be provided by Joke)`

-   Input/output of each step of the pipeline(s)?

\> Yogi:

`1. & 2. model validation and simulation`
` * Input: `
`  - General parameters of the model (spatial extent, number and identity of genes, number of mitoses etc)`
`  - Input values for model parameters (randomized)`
`  - Initial conditions, and concentrations of external inputs to the model`
`  - Optional: history for delay equation solver`
` * The following are only required for 1. model validation:`
`  - Optimization parameters: `
`   - pLSA: initial temperature, Lambda parameter etc;        `
`   - piES: size of population, number of islands, etc.`
`  - Limits of search space`
`  - Data for model fitting (optional: penalty data for determining collective penalty function for regulatory parameters).`
`3. Joke: could you provide this?`

-   Options of the pipeline(s)?

\> Yogi:

`* (many! see comments in the code)`

