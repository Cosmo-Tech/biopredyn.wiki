Requirements
============

Proposed solution: federation through data
------------------------------------------

-   Simulation encoding standard to be chosen

`* Model, results and pipeline encoded in the simulation file`
` * [wiki:Resources/Languages/SBRML SBRML] discarded (lack of implementation)`
` * [wiki:Resources/Languages/SED-ML SED-ML] preferred (existing Java and .NET implementations, important community commitment)`

-   C++ SED-ML library to be developed

`* Wrappers for Python, Matlab...`

-   Python engine

`* Parse the SED-ML file`
`* Execute the encoded pipeline by making system calls to the relevant tools`

[Image(architecture\_proposal.png)](Image(architecture_proposal.png) "wikilink")

[Image(component\_call.png)](Image(component_call.png) "wikilink")

