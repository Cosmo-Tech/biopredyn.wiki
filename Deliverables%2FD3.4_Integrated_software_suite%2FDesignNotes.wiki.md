Design notes
============

SED-ML
------

After reading [level 1 version 2 specifications](http://sed-ml.org/specifications.html):

` * 2.2.1 implies a dependency towards an implementation of [wiki:Resources/Languages/MathML MathML] 2.0.`
`   This is provided by [wiki:Resources/ModelFormats/SBML SBML]. Inquire on such implementation and the`
`   possibility to rely on libSBML instead of providing the library`
`   directly.`
` * 2.4.2.6.1 requires the ability to interpret MathML computations.`
`   How to realize this ? (not in `[`XSLT`](http://www.w3.org/TR/xslt20/)` at least)`
` * 2.2.2.1 implies that Model references are [wiki:Resources/Guidelines/MIRIAM MIRIAM] URI scheme compliant`
`   and use predefined URN based on MIRIAM resources. 2.4.1.2 mentions`
`   model sources examples to be urn:... http:...  What about using`
`   local files?`
` * 2.3.1 refers to SBML specifications for type SId (datatype derived from the basic XML type string). Can we use the SBML code or do we need to replicate?`
` * 2.3.3.2 Notes are XHTML-based. Does this imply a dependency towards`
`   an implementation library? (in a similar fashion as MathML)`
` * 2.3.3.3 is an open door to very open annotation formats. In particular`
`   it refers explicitly to SBML specifications which must thus be read!`
`   The example of listing 2.11 uses [wiki:Resources/Guidelines/RDF RDF] (and bqmodel). Copasi-ML also`
`   uses RDF but this implies depending on another library implementing RDF!`
`   Inquire on how Copasi does this (what is the RDF implementation they`
`   use, is it portable...)`
` * TODO: make an explicit list of SED-ML dependencies (libraries).`

