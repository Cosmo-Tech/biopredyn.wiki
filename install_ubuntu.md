Ubuntu (11.10 and later)
---------------

### Dependencies

#### CMake

      sudo apt-get install cmake
      sudo apt-get install cmake-curses-gui
            
#### Git

      sudo apt-get install git
            
#### Python 2.7

      sudo apt-get install python2.7 python2.7-dev
            
##### pip

      sudo apt-get install python-pip
              
##### Other Python dependencies

      sudo apt-get install python-numpy
      sudo apt-get install python-matplotlib
      sudo apt-get install python-scipy
      sudo pip install bioservices

#### SWIG 2.0

      sudo apt-get install swig2.0
            
#### GLPK

Download the latest `glpk` package (`glpk-X.Y.tar.gz`) from the
[project download page](http://ftp.gnu.org/gnu/glpk/) and extract
it. Navigate to the freshly created `glpk-X.Y` folder and install
the package:

      cd glpk-X.Y
      ./configure
      make
      make install

#### Doxygen

      sudo apt-get install doxygen
            
#### CLAPACK

Download the latest `CMake` packaged version (`clapack-X.Y.Z-CMAKE.tgz`)
from the [project home page](http://www.netlib.org/clapack), then
extract it. Navigate to the freshly created `clapack` folder, and
install the package:

      cd clapack
      mkdir build
      cd build
      cmake ..
      make
            
#### Expat

      sudo apt-get install libexpat1 libexpat1-dev
            
#### Raptor

      sudo apt-get install libraptor1
            
### BioPreDyn integrated software suite prototype

First of all the project source code must be checked-out using `Git`.
Open a command shell, navigate to the folder where the `BioPreDyn`
software should be installed and type:

      git clone https://github.com/bmoreau/biopredyn.git
      cd biopredyn
      git submodule init
      git submodule update
          
When `Git` is done with it, open a shell, navigate to the freshly
checked-out biopredyn folder and type:

      cd biopredyn
      mkdir BUILD
      cd BUILD
      cmake ..
      make
      make install
      make test
          
`CMake` options can be more finely tuned by using `ccmake` instead of
`cmake`.