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
      sudo apt-get install python-glpk
      sudo pip install bioservices

#### SWIG 2.0

      sudo apt-get install swig2.0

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
          
When `Git` is done with it, create a BUILD folder and build the
package:

      mkdir BUILD
      cd BUILD
      cmake ..
      make
      make install
      make test
          
`CMake` options can be more finely tuned by using `ccmake` instead of
`cmake`.