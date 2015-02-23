Windows 7
---------

### Changing the path environment variable

Several `Windows` dependencies require the path environment variable to
be changed. To do so, open the **Control panel**, then click on
**System**; in the system panel window, click on **Advanced system
settings** (see below).

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/system_panel.png)

In the system properties window, click on **Environment Variables...**;
another window pops up. Select **Path** in the list of system variables,
and click **Edit...**

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/environment_variables.png)

Append the absolute path to the folder of interest at the end of the
**Variable value** string, semicolon separated. Be careful not to
accidentally modify the rest of the variable value.

![](https://raw.githubusercontent.com/wiki/bmoreau/biopredyn/pictures/edit_system_variable.png)

### CMake

Download the latest stable version from the [CMake download
page](http://www.cmake.org/cmake/resources/software.html) then run the
installer and follow the instructions.

### Microsoft Visual Studio 2008

Download [Visual C++ 2008 Express]
(http://go.microsoft.com/?linkid=7729279)
then run the executable and follow the instructions.

### Git

Download the latest Windows installer from the [Git project download
page](http://git-scm.com/downloads), run the installer and follow the
instructions; installation options can be left to their default state,
except in the "Adjusting your PATH environment" window: choose the
second option ("Use Git from the Windows Command Prompt").

### SWIG

The latest version of swigwin can be downloaded from the [SWIG download
page](http://www.swig.org/download.html). Unzip it, then add the folder
containing `swig.exe` to the Path environment variable.

### Python 2.7

Download the Windows installer (Python 2.7.X Windows Installer) from the
[Python download page](http://www.python.org/download/), run it and
follow the instructions; in the "Customize Python 2.7.7" window, select
the "Add python.exe to Path" option. Do not use the 64-bit installer even
for 64-bit versions of Windows.

#### easy\_install

Download ez\_setup.py from the [setuptools download
page](https://bitbucket.org/pypa/setuptools/downloads) then open a
command prompt, navigate to the folder where ez\_setup.py was downloaded
and type:

      python ez_setup.py
            
Now add `/path/to/Python27/Tools/Scripts` to the system Path.

#### NumPy

Download the latest win32 installer
(numpy-X.Y.Z-win32-superpack-python2.7.exe) at the [NumPy download
page](http://sourceforge.net/projects/numpy/files/NumPy/) and install
it.

#### SciPy

Download the latest win32 installer
(scipy-X.Y.Z-win32-superpack-python2.7.exe) at the [SciPy download
page](http://sourceforge.net/projects/scipy/files/scipy/) and install
it.

#### matplotlib

Download the latest win32 installer (matplotlib-X.Y.Z.win32-py2.7.exe)
at the [matplotlib download
page](https://github.com/matplotlib/matplotlib/downloads/) and install
it.

### Expat

Download the latest installer from the [Expat Sourceforge
repository](http://sourceforge.net/projects/expat/files/expat_win32/)
and install it. Add [path/to/Expat]/Source/lib and [path/to/Expat]/Bin
to the environment Path variable.

### CLAPACK

Download the latest `CMake` packaged version (`clapack-X.Y.Z-CMAKE.tgz`)
from the [project home page](http://www.netlib.org/clapack), then
extract it. Navigate to the freshly created `clapack` folder, and
install the package:

      cd clapack
      mkdir build
      cd build
      cmake -G "NMake Makefiles" ..
      nmake
          
### BioPreDyn integrated software suite prototype

First of all the project source code must be checked-out using `Git`.
Open a command shell, navigate to the folder where the `BioPreDyn`
software should be installed and type:

      git clone https://github.com/TheCoSMoCompany/biopredyn.git
      cd biopredyn
      git submodule init
      git submodule update

When `Git` is done with it, open a Visual Studio 2008 Command Prompt,
then navigate to the freshly checked-out biopredyn folder and type:

      mkdir BUILD
      cd BUILD
      cmake -G "NMake Makefiles" ..
      nmake install
      ctest
          
`CMake` options can be more finely tuned in `CMake` graphical user
interface by typing the command `cmake-gui` instead of `cmake`.