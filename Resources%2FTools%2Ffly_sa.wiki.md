fly\_sa
=======

-   Simulated annealing solver for Drosophila melanogaster developmental gene regulatory network inference from gene expression data;
-   Developed / maintained by [CRG](http://pasteur.crg.es/portal/page/portal/Internet/);
-   Language: C++
-   License: ?
-   I/O format:

`* [wiki:Resources/DataFormats/fly_format fly_format] (made in CRG)`

-   Dependencies:

`* `[`GSL`](http://www.gnu.org/software/gsl/)`;`
`* `[`Sundials`](https://computation.llnl.gov/casc/sundials/main.html)`;`
`* `[`OpenMPI`](http://www.open-mpi.org/)` (optional).`

-   Implementation of a parallelized Lam simulated annealing solver; this algorithm is, by definition, extremely slow, but robust.
-   References:

`* Chu, K.-W., Deng, Y., & Reinitz, J. (1999). `[`Parallel` `Simulated` `Annealing` `by` `Mixing` `of` `States`](http://linkinghub.elsevier.com/retrieve/pii/S0021999198961344)`. Journal of Computational Physics, 148(2), 646–662. `[`doi:10.1006/jcph.1998.6134`](doi:10.1006/jcph.1998.6134)

