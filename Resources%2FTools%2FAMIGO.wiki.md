AMIGO
=====

-   Matlab toolbox for advanced model identification in systems biology;
-   Developer / maintainer:

`* `[`IIM-CSIC` `(Instituto` `de` `Investigaciones` `Marinas` `-` `Consejo` `Superior` `de` `Investigaciones` `Científicas)`](http://www.iim.csic.es/)

-   Language:

`* Matlab`
`* Code generation in C and Fortran`

-   License:

`* `[`Creative` `Commons` `3.0`](http://creativecommons.org/licenses/by-nc-nd/3.0/)

-   I/O format: Matlab, Fortran, SBML
-   Dependencies:

`* Matlab`

-   Useful links:

`* `[`Official` `website`](http://www.iim.csic.es/~amigo/index.html)`;`
`* `[`Documentation`](http://www.iim.csic.es/~amigo/tutorial.html)`.`

AMIGO project structure
-----------------------

-   Preprocessor folder:

`* Code generation files;`
`* Check whether the data structure, model structure, and more generally input files are correctly set;`
` * If requirements are not met, execution stops and warning message is returned.`

-   Kernel folder:

`* Where all the code happens;`
`* Basic tasks, solvers, computational tasks.`
`* The user should not modify it;`

-   Postprocessor folder:

`* Reports, plots, result related tasks.`

-   Examples:

`* Various examples of AMIGO models including the batch bacteria growth model and the alpha pinene model (the ones described in Eva's slides).`

Notes
-----

-   Source code:

`* Optional steps are marked with a '[]' in the comments.`

-   FORTRAN compilers:

`* Two are provided by the package in Preprocessor/auxiliary;`
` * Gnu compiler`
` * ?`
`* That in order to avoid compatibility problems when FORTRAN compilers are changing, etc.`

-   LibSBML is required for SBML model acquisition.
-   Key AMIGO files for analyzing the code: AMIGO\_ivpsol.m, AMIGO\_sens.m

Observation functions:

-   When doing experiments, biologists sometimes observe a combination of variables instead of only one;
-   The observation function is the mathematical expression of this combination of variables;
-   Example:

`* Model with variables `\(X_1,X_2,...,X_{10}\)
`* Observation function is a set of equations expressing the relationships between the experiment's output and the model variables:`
` * `\(Y_1=2*X_1+\frac{X_3}{X_4+8}\)
` * `\(Y_2=X_6\)
` * …`
` * `\(Y_{N}=\frac{6}{X_1}\)

