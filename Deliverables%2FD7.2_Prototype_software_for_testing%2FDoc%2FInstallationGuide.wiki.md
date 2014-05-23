!BioPreDyn software suite prototype - Installation
==================================================

This code is the deliverable 7.2 of the !BioPreDyn project ("Prototype Software for Testing: User-friendly version of prototype software for testing in a setting for industrial applications").

For more information about the development tasks related to the !BioPreDyn project (and the content of the deliverable 7.2), please visit the developer's wiki: <https://thecosmocompany.com/biopredyn-trac/>

For more information about the !BioPreDyn project itself, please refer to the official project website: <http://www.biopredyn.eu/>

Ubuntu 32-bit/64-bit (11.10 or later)
-------------------------------------

### C++ compiler / make

### CMake

### Subversion

### libXML2

### Python

#### pip

#### Other python dependencies

### SWIG

### libbzip2

### Doxygen

### Graphviz

### Package

Once all the dependencies have been installed, open a shell and type ; it will ensure the built libraries can be accessed by applications at runtime.

Project source code must be checked out using Subversion: When prompted for it, use your provided login/password. When the check-out is complete, navigate to the biopredyn folder and build the package:

Windows 32-bit (XP, 7)
----------------------

### Microsoft Visual Studio 2010 Express

Download Visual C++ 2010 Express from <http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs#DownloadFamilies_4> Run the executable and follow the instructions.

### CMake

Download the latest stable version from <http://www.cmake.org/cmake/resources/software.html>, then run the installer and follow the instructions.

### Subversion

Download Apache Subversion from <http://www.visualsvn.com/downloads/>, run the installer and follow the instructions.

### SWIG

The latest version of swigwin can be downloaded from <http://www.swig.org/download.html>. Unzip it then add the folder containing swig.exe to the Path environment variable.

### Python

Download the Windows installer from <http://www.python.org/download/>, run it and follow the instructions.

#### easy\_install

Download ez\_setup.py from <https://bitbucket.org/pypa/setuptools/downloads> then open a command prompt, navigate to the folder where ez\_setup.py was downloaded and type: Now navigate to the Python installation folder (default C:\\Python27) and type: This will add useful Python folders to the path.

#### !NumPy

Download the win32 installer at <http://sourceforge.net/projects/numpy/files/NumPy/1.8.1/numpy-1.8.1-win32-superpack-python2.7.exe/download> and install it.

#### matplotlib

Download the installer for the last version (matplotlib-X.Y.Z.win32-py2.7.exe) at <https://github.com/matplotlib/matplotlib/downloads/> and install it.

#### Other dependencies

### GnuWin32

The dependencies of this category must be installed in the same folder; it is done automatically for the first two ones (as win32 installers exist), it has to be done manually for the last one.

#### bzip2

Download the latest bzip2-X.Y.Z-setup.exe from <http://sourceforge.net/projects/gnuwin32/files/bzip2/> and install it.

#### libiconv

Download the latest libiconv-X.Y.Z-1.exe from [libiconv](http://sourceforge.net/projects/gnuwin32/files/libiconv/1.9.2-1/) download page and install it. As it will be installed in the same repository than bzip2, it is not necessary to change the path.

#### libXML2

Download the latest version (libxml2-X.Y.Z.win32.zip) at the [XMLSoft](http://xmlsoft.org/sources/win32/) download page and extract it. The resulting library folders (i.e. bin, include and bin) must be merged with the ones in GnuWin32 (see bzip2 paragraph above).

### Doxygen

Download the latest binary package (doxygen-X.Y.Z-setup.exe) at <http://www.stack.nl/~dimitri/doxygen/download.html> and install it.

### Graphviz

Download the latest installer (graphviz-X.Y.msi) at <http://www.graphviz.org/Download_windows.php> and execute it.

### Package

Project source code must be checked out using Subversion: When prompted for it, use your provided login/password. When the check-out is complete, open a Visual Studio Command Prompt (2010), then navigate to the freshly checked-out biopredyn folder and type: Microsoft Visual Studio is used for compiling and building the project:

-   Start Microsoft Visual Studio;
-   Set the solution configuration to "Release";
-   Right-click on the ALL\_BUILD target in the solution explorer tree, then choose

` "Build" in the contextual menu;`

-   When it is done, do the same for the RUN\_TESTS target.

Alternatively, if the correct CMake generator was used to generate Makefiles, NMake can be used instead of Microsoft Visual Studio. Simply type the following commands after CMake generation:

Known problems
==============

-   CellNOpt.wrapper installation (Windows XP32): the CellNOpt library in itself

` is not a problem; however, rpy2 is quite tricky to install on Windows`
` platforms. The following steps gave satisfying results on Windows XP 32`
` bits:`
`* Install R 2.15.3 (other versions not tested - did not work with R 3.0.x)`
`* Install rpy2: compiling the sources on Windows proved to be painful and`
`  eventually unsuccessful. The only - unofficial - working binary`
`  distribution of this library was found here:`

`  Install it:`
` * Add the path to R.dll to the PATH environment variable (in my case`
`   D:\Env\R-2.15.3\bin\i386)`
` * Add the R_HOME environment variable (in my case D:\Env\R-2.15.3)`
` * Add the R_USER environment variable (your Windows username)`
`* Install pywin32 (http://sourceforge.net/projects/pywin32)`
`* Install cellnopt.wrapper; the best way to do so consists in using the`
`  easy_install tool:`

-   matplotlib installation:

`* There might be a version problem with the version of distribute; in that case,`
`  type:`
`  `
`* It might fail on !Ubuntu/Debian with a missing png.h error; in that case, type:`
`  `

### Misc - To be processed

-   [COBRApy](http://sourceforge.net/projects/opencobra/files/python/cobra/0.2.1/):

` library of tools for systems biology model analysis, originally a Matlab`
` toolbox; a Python version is now available. Dependency:`
`* `[`pyGLPK` `solver`](http://tfinley.net/software/pyglpk/)`.`

-   [COPASI Python bindings](http://www.copasi.org): library for the simulation

` and analysis of biochemical networks.`

-   [CellNOpt.wrapper](http://www.ebi.ac.uk/~cokelaer/cellnopt/wrapper/):

` Python wrapper for CellNOptR, a package for signalling pathways`
` optimization in R. It requires:`
`* `[`R`](http://www.r-project.org/)
`* Windows 32 specific dependencies:`
` * `[`rpy2`](http://rpy.sourceforge.net/rpy2.html)`: a Python interface for R.`
` * `[`pywin32`](http://sourceforge.net/projects/pywin32)

