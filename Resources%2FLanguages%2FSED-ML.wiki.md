SED-ML (Simulation Experiment Description Markup Language)
==========================================================

-   XML-based format for the description of simulation experiments.
-   Developed / maintained by:

`* `[`COMBINE` `effort`](http://co.mbine.org/)

-   License: ?
-   Software tools using the language:

`* [wiki:Resources/Tools/CellDesigner CellDesigner]`
`* [wiki:Resources/Tools/COPASI COPASI]`

-   Similar to [wiki:Resources/Languages/SBRML SBRML]; uses the same structure for the output of the model.
-   Useful links:

`* `[`Official` `website`](http://sed-ml.org/index.html)
`* `[`Related` `paper`](http://www.springerlink.com/index/N67N137071431XT7.pdf)

Eric's notes
------------

`sed-ml-L1V2.pdf`
` * 2.2.1 implies a dependency towards an implementation of MathML 2.0.`
`   This is provided by SBML. Inquire on such implementation and the`
`   possibility to rely on libSBML instead of providing the library`
`   directly.`
` * 2.4.2.6.1 requires the ability to interpret MathML computations.`
`   How to realize this ? (not in xslt at least)`
` * 2.2.2.1 implies that Model rerefences are (MIRIAM URI scheme)`
`   and uses predefined URN based on MIRIAM resources. 2.4.1.2 mentions`
`   model sources examples to be urn:... http:...  What about using`
`   local files ?`
` * 2.3.1 refers to SBML specifications for type SId. Can we use the`
`   SBML code or do we need to replicate ?`
` * 2.3.3.2 Notes are xhtml based. Does this imply a dependency towards`
`   an implementation library ? (in a similar fashion as MathML)`
` * 2.3.3.3 is an open door to very open annotation formats. In particular`
`   it refers explictly to SBML specifications which must thus be read !`
`   The example of listing 2.11 uses RDF (and bqmodel). Copasi-ML also`
`   uses RDF but this implies depending on anoter library implementing RDF !`
`   Inquire on how Copasi does this (what is the RDF implementation they`
`   use, is it portable....)`
` * TODO: make an explicit list of SED-ML dependencies (libraries).`

