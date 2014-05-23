[PageOutline(1-3,,)](PageOutline(1-3,,) "wikilink")

Deliverable 3.4 / 8.3 - Integrated suite of tools
=================================================

Status
------

-   Architecture proposal validated by the consortium during [wiki:Minutes/20130304\_NaplesAnnualMeeting Naples annual meeting]
-   Information from the literature has been gathered and is being reviewed (SED-ML, SBML, data binding)
-   Several meetings to be planned in the next two months (EBI, CWI, SED-ML community)

`* `**`Delivery` `date`**`: M42 (March 2015)`

Goals and objectives
--------------------

From !BioPreDyn description of work:

**`D3.4)` `Integrated` `Suite` `of` `Tools`**`: Integrated software-suite for iterative multi-scale model building providing tools for all the steps in the modelling cycle; documentation describing the suite, incl. algorithm comparison & applications.`

**`D8.3)` `Integrate` `Software` `Suite`**`: Integrated software suite implementing the methods and tools developed during this project in an interoperable, user-friendly and well-supported way.`

The objective of this deliverable is to integrate the tools developed by the consortium in a common software framework implementing the [wiki:Resources/Modeling/SBModelBuildingCycle systems biology modeling cycle]. This suite will allow the user to define systems biology analysis pipelines, to choose which tool to use for each step of this pipeline, and execute it.

Agenda
------

-   **2012/12/17 [wiki:Deliverables/D3.4\_Integrated\_software\_suite/Minutes/20121217\_VigoMeeting Vigo meeting - CSIC]**

`* [wiki:Resources/Tools/AMIGO AMIGO] technical specifications`
`* Discussion about its integration in the final software suite`

-   **2013/01/17 [wiki:Deliverables/D3.4\_Integrated\_software\_suite/Minutes/20130118\_BarcelonaMeeting Barcelona meeting - CRG]**

`* `*`Drosophila` `melanogaster`*` developmental GRN analysis pipeline detailed description`
`* [wiki:Resources/Tools/fly_sa fly_sa] and [wiki:Resources/Tools/fly_gui fly_gui] technical specifications`

-   **2013/01/24 [wiki:Deliverables/D3.4\_Integrated\_software\_suite/Minutes/20130124\_ManchesterMeeting2 Manchester meeting - UNIMAN]**

`* [wiki:Resources/Tools/COPASI COPASI] technical specifications`
`* Tentative software suite architecture`

-   **2013/05/21 [wiki:Deliverables/D3.4\_Integrated\_software\_suite/Minutes/20130523\_CWI\_sessions\_conclusion Amsterdam meeting - CWI]**

`* Systems biology model building related specifications;`
`* Matlab work flow.`

Stakeholders
------------

-   !BioPreDyn: all partners;
-   CoSMo: Eric Boix, Bertrand Moreau.

### Development team (CoSMo)

-   1 BIO developer

`* Bertrand Moreau`

-   1 CoSMo project manager / scientific expert

`* Eric Boix`

### Funding sources, budget (resources)

-   10 + 18 months: 1 FTE BIO DVP

Risks
-----

Medium / High:

-   Limited interoperability between tools to be integrated due to the multiple languages and platforms used.
-   Hidden dependencies (MathML for instance, seems to be required) may increase the estimated development cost, therefore impacting the delivery date.

Small:

-   Missing steps: for a given step of the SB model building cycle, there might be no corresponding tool in the consortium.

### Log Issue

<Put here the log of issues>

Technical aspects
-----------------

### Software in use and to integrate

[TitleIndex(Resources/Tools/, hideprefix)](TitleIndex(Resources/Tools/, hideprefix) "wikilink")

Documentation and references
----------------------------

\#ref

### Project documentation

-   [wiki:Deliverables/D3.4\_Integrated\_software\_suite/Needs Needs]
-   [wiki:Deliverables/D3.4\_Integrated\_software\_suite/Requirements Requirements]

### Meeting minutes

[TitleIndex(Deliverables/D3.4\_Integrated\_software\_suite/Minutes/, hideprefix)](TitleIndex(Deliverables/D3.4_Integrated_software_suite/Minutes/, hideprefix) "wikilink")

### Scientific references

-   Hucka, M., Finney, A., Sauro, H. M., Bolouri, H., Doyle, J. C., Kitano, H., Arkin, a. P., et al. (2003). [The systems biology markup language (SBML): a medium for representation and exchange of biochemical network models](http://bioinformatics.oxfordjournals.org/content/19/4/524). Bioinformatics, 19(4), 524–531. <doi:10.1093/bioinformatics/btg015>
-   Köhn, D., & Novere, N. Le. (2008). [SED-ML–an XML format for the implementation of the MIASE guidelines](http://www.springerlink.com/index/N67N137071431XT7.pdf). Computational Methods in Systems Biology, 176–190.
-   Balsa-Canto, E., & Banga, J. R. (2011). [AMIGO, a toolbox for advanced model identification in systems biology using global optimization](http://bioinformatics.oxfordjournals.org/content/early/2011/06/17/bioinformatics.btr370.abstract). Bioinformatics (Oxford, England), 27(16), 2311–3. <doi:10.1093/bioinformatics/btr370>
-   Dada, J. O., Spasić, I., Paton, N. W., & Mendes, P. (2010). [SBRML: a markup language for associating systems biology data with models](http://www.ncbi.nlm.nih.gov/pubmed/20176582). Bioinformatics (Oxford, England), 26(7), 932–8. <doi:10.1093/bioinformatics/btq069>
-   Hoops, S., Sahle, S., Gauges, R., Lee, C., Pahle, J., Simus, N., Singhal, M., et al. (2006). [COPASI--a COmplex PAthway SImulator](http://www.ncbi.nlm.nih.gov/pubmed/17032683). Bioinformatics (Oxford, England), 22(24), 3067–74. <doi:10.1093/bioinformatics/btl485>
-   Cokelaer, T., Pultz, D., Harder, L. M., Serra-Musach, J., & Saez-Rodriguez, J. (2013). [BioServices: a common Python package to access biological Web Services programmatically](http://www.pubmedcentral.nih.gov/articlerender.fcgi?artid=3842755&tool=pmcentrez&rendertype=abstract). Bioinformatics (Oxford, England), 29(24), 3241–2. <doi:10.1093/bioinformatics/btt547>
-   Takizawa, H., Nakamura, K., Tabira, A., Chikahara, Y., Matsui, T., Hiroi, N., & Funahashi, A. (2013). [LibSBMLSim: a reference implementation of fully functional SBML simulator](http://www.pubmedcentral.nih.gov/articlerender.fcgi?artid=3661052&tool=pmcentrez&rendertype=abstract). Bioinformatics (Oxford, England), 29(11), 1474–6. <doi:10.1093/bioinformatics/btt157>

