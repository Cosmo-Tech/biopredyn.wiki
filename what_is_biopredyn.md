# What is the BioPreDyn software suite?
One of BioPreDyn's main objectives is the development of a software platform integrating several tools for running dry experiments on numerical models: the BioPreDyn software suite. More specifically, this platform should be an implementation of the [systems biology model building cycle](sb_model_building_cycle), and allow the execution of **simulation work flows**. As such, it should include the following elements:
* A **work flow** editor that allows users to edit a file describing the systems biology modeling cycle steps that should be applied to the model as part of the model life cycle;
* A **collection of simulation libraries and tools**, capable of performing one or more of the cycle steps;
* A **parser** for reading the work flow, describing the tasks, and passing them to the simulation engine;
* A **simulation engine** capable of dispatching the tasks read by the parser to the corresponding simulation tools.

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/proposal_complete.png)

In addition to those high level specifications, a pre-study  based on cases provided by several consortium members lead to the identification of the following technical requirements:
* The developed tool should be as **user-friendly** as possible, and therefore requires a graphical user interface;
* As an implementation of the model building cycle, the developed software should offer **modularity** when building a numerical experiment;
* **Standards for data, model or simulation formats** should be used in order to make the interfacing with other tools easier.

## Implementation
With those requirements in mind, CSM developed a prototype written in Python, and made available (through a Subversion  server) to all consortium members.

### Standard languages
The following languages are currently used in deliverable 7.2:
* As a work flow description language: [Simulation Experiment Description Markup Language (SEDML)](http://sed-ml.org/)
* For model representation: [Systems Biology Markup Language (SBML)](http://sbml.org/Main_Page)
* As a numerical result description language: [Numerical Markup Language (NuML)](http://code.google.com/p/numl/)

As a consequence, tools to be integrated in the software suite should be compatible with those technologies, when required. More specifically, dedicated parsers are used for manipulating files written in those languages: libsedml for SED-ML files, libsbml for SBML files, and libnuml for NuML files. Those libraries are currently integrated as a built-in dependencies in the BioPreDyn prototype.

### Collections of tools
The BioPreDyn prototype relies on several tools for writing or reading specific file formats, running simulations, displaying results, etc, as pictured below:

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/biopredyn_modules_3.png)

Among those tools, the built-in dependencies (namely libSEDML, libSBML, libNuML, libSBMLSim, CobraPY and COPASI) are compiled, built and installed with the project. External dependencies have to be installed separately.

### Engine
Developed in Python, the engine of the prototype is divided into five components, as shown below:

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/prototype_uml.png)

* **Model component**: for SBML model manipulation and modifications. In particular, changes in the model (such as changing the initial value of a parameter, or removing or adding elements) are implemented in this component.
* **Simulation component**: handles the different types of simulations to be executed in the current numerical experiment. In SEDML, a simulation is defined as an algorithm along with the set of parameters it requires.
* **Task component**: running a task means executing a simulation with a specific model. This component handles all the aspects of the execution of a task; this is where external simulation engines are called. Results of simulations are also part of this component.
* **Data generation component**: for post-processing the result of simulations, and preparing them for output (graphical or not).
* **Output component**: processes the data generated in the data generation component. Data can be displayed as a 2D or 3D plot, or exported as a NuML or CSV file.
