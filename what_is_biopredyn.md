# What is the BioPreDyn software suite?
One of BioPreDyn's main objectives is the development of a software platform integrating several tools for running dry experiments on numerical models: the BioPreDyn software suite. More specifically, this platform should be an implementation of the systems biology model building cycle. As such, it should include the following elements:
* A **work flow** editor that allows users to edit a file describing the systems biology modeling cycle steps that should be applied to the model as part of the model life cycle;
* A **collection of simulation libraries and tools**, capable of performing one or more of the cycle steps;
* A **parser** for reading the work flow, describing the tasks, and passing them to the simulation engine;
* A **simulation engine** capable of dispatching the tasks read by the parser to the corresponding simulation tools.

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/proposal_complete.png)

In addition to those high level specifications, a pre-study  based on cases provided by several consortium members lead to the identification of the following technical requirements:
* The developed tool should be as user-friendly as possible, and therefore requires a graphical user interface;
* As an implementation of the model building cycle, the developed software should offer modularity when building a numerical experiment;
* Standards for data, model or simulation formats should be used in order to make the interfacing with other tools easier.
