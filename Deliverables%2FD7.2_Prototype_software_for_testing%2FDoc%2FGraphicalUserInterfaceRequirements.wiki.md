GUI requirements
================

This page lists the requirements for the deliverable 7.2 graphical user interface. As a prototype, only a subset of the final features will be made available to the user in deliverable 7.2; this is reflected in the proposed user interface, which is designed with respect to these features.

Prototype basic features
------------------------

a. Open a work flow.

`* Choose a work flow file on disk and load it in memory.`

b. Display a work flow.

`* Display all the elements of the work flow (models, tasks, data generators,`
`  outputs...) `

c. Execute a work flow.

`* Tasks contained by the work flow are executed sequentially, using the tools`
`  associated with each one of them.`

d. Display "displayable" outputs.

`* 2D / 3D plots.`

e. Write reports on disk.

`* Choice of the export format(s).`
`* Choice of the location.`

f. Change the tool associated with a Task. g. Change the value of an argument used by a Task. h. Save a work flow.

`* Choice of the location.`
`* Opened file can be overwritten, or a new file can be specified.`
`* Write the work flow file on disk with all the modifications made by the`
`  user.`

Proposed interface
------------------

### Main window

This window opens when the !BioPreDyn prototype is executed.

[Image(draft\_gui\_main.png)](Image(draft_gui_main.png) "wikilink")

1. Menu bar - gives access to every feature available to the user through

`  specialized drop menus, more specifically:`
`* The 'File' menu gives access to basic file handling options (open/save a`
`  file, export results).`
`* The 'Edit' menu gives access to work flow element editing actions.`
`* Etc.`

2. Tool bar - displays shortcut buttons to commonly used features such as

`  opening a new work flow, saving the current work flow, executing the`
`  current work flow, etc.`

3. Status bar - displays information related to the ongoing operation. For

`  instance, while opening a work flow file, it could display this message:`
`  "Opening work flow."`

4. Tab panel - displays each displayable output in a separate tab. Basic

`  graphical manipulation should be made available to the user (zoom in,`
`  zoom out, etc).`

5. Tree view - displays work flows as hierarchical trees. A tree can be

`  collapsed or extended via its nodes or its contextual menu (accessed`
`  by right-clicking it). Specific contextual menus give access to element`
`  related content:`
`* Task element contextual menu gives access to the "Modify task" action;`
`  clicking it makes the task editing window popping up (see below).`
`* Simulation element contextual menu gives access to the "Modify`
`  simulation" action; clicking it makes the simulation editing window`
`  popping up.`

### Task editing window

This window pops up when the "Modify task" action is triggered; it allows the user to change the values of Task element parameters.

[Image(draft\_gui\_task\_editor.png)](Image(draft_gui_task_editor.png) "wikilink")

6. Drop-list displaying the possible values of the modelReference field in

`  the current Task element; only the names of the models listed in the`
`  current work flow's listOfModels element are available in this list.`

7. Drop-list displaying the possible values of the simulationReference

`  field in the current Task element; only the names of the simulations`
`  listed in the current work flow's listOfSimulations element are`
`  available in this list.`

8. Drop-list displaying the tools available for executing the operation

`  encoded by the current Task element. Only the tools currently installed`
`  on the user's machine (and made available to the !BioPreDyn prototype`
`  application programming interface) are displayed in this list.`

9. Cancellation button. Discard all the changes made to the current Task

`  element since this window was opened and close it.`

10. Confirmation button. Apply all the changes made to the current Task

`  element since this window was opened and close it.`

### Simulation editing window

This window pops up when the "Modify simulation" action is triggered; it allows the user to change the values of Simulation element parameters. Since the number of parameters associated with a Simulation element changes (depending on the encoded algorithm - a parameter estimation will require a different set of parameters than a uniform time course).

[Image(draft\_gui\_simulation\_editor.png)](Image(draft_gui_simulation_editor.png) "wikilink")

9. Cancellation button. Discard all the changes made to the current

`  Simulation element since this window was opened and close it.`

10. Confirmation button. Apply all the changes made to the current

`  Simulation element since this window was opened and close it.`

11. Editable text field. Constrains the input depending on the expected

`  parameter type (the text field associated with an integer parameter`
`  will only accept an integer).`

12. Drop-list for restricted parameters (boolean, enumeration...). Only

`  displays the legal options for the associated parameter.`

