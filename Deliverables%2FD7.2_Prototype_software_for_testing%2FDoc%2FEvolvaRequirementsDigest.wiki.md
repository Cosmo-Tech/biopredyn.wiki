D7.2 Specifications digest
==========================

This document consists in comments, remarks and ideas written about the [specifications document](https://thecosmocompany.com/biopredyn-trac/attachment/wiki/Deliverables/D7.2_Prototype_software_for_testing/Doc/EvolvaRequirementsDigest/BioPreDyn%20Software%20Specifications.docx) provided by Evolva on July 2nd 2013.

Overall software architecture
-----------------------------

Proposed architecture is centered on the module 1, which regroups a model editor, visualization facilities both for model and data, and an engine for the execution of the encoded pipeline. A few questions remain though:

-   How do other modules fit in the picture? Module 2, 3 and 4 are - according to

` !BioPreDyn's description of work - models that can be run using the software`
` suite. However, Evolva's proposal seems to go in the direction of a module for`
` each use case, which leads to the following question: should we develop`
` specific features for each use case, leading to several modules? Or should we`
` keep module 1 generic enough to handle all required models?`

-   Is this compatible with the underlying architecture envisioned in the software

` design notes?`

Module 5: application, biotechnological production process
----------------------------------------------------------

Depends on module 2 - Large-scale models for microorganisms - only. The document is quite precise on what is required for this module; a set of specific tools, along with a collection of methods:

-   Tools

`* Metabolic engineering: part of the simulation engine. Required operations`
`  can all be handled by the Change element of the SED-ML language and/or by`
`  editing the SBML model; note that those modifications should be saved in`
`  a (different?) SBML file.`
`* Strain optimization: to be investigated, starting with !OptFlux.`
`* ^13^C analysis: to be investigated.`
`* Simulation of growth conditions / fermentation: essentially modifying input`
`  variables (concentration in reactants, temperature...) in order to optimize`
`  the biomass production. To be investigated, starting with !OptFlux.`
`* Visualization of metabolic pathways: to be investigated. Part of the model`
`  editor?`
`* Parameter estimation and optimization: see COPASI / AMIGO for implementations`
`  available to !BioPreDyn developers.`
`* Plugins: !BioModels already taken into account (as deliverable 1.2), it will`
`  probably be a dependency of the project. Additional tools can be added`
`  through Task calls in SED-ML.`

-   Methods

`* Flux Balance Analysis (FBA): look for implementations in systems biology`
`  libraries.`
`* Elementary flux mode (EFM): look for it in COPASI libraries.`
`* Time course and steady state simulation: already implemented in the`
`  prototype.`
`* Metabolic Control Analysis (MCA): look for it in COPASI libraries.`
`* Minimization of Metabolic Adjustment (MOMA): available implementation?`
`* Regulatory ON/OFF minimization of metabolic flux changes (ROOM): available`
`  implementation?`

