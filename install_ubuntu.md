Ubuntu (11.10 and later)
---------------

### Dependencies

#### CMake

      sudo apt-get install cmake
      sudo apt-get install cmake-curses-gui
            

#### Git

      sudo apt-get install git
            

#### libXML2

      sudo apt-get install libxml2 libxml2-dev libxslt1-dev
            

#### Python 2.7

      sudo apt-get install python2.7 python2.7-dev
            

##### pip

      sudo apt-get install python-pip
              

##### Other Python dependencies

      sudo pip install numpy
      sudo pip install matplotlib
      sudo pip install sympy
      sudo pip install pandas
      sudo pip install bioservices
      sudo pip install lxml
      sudo apt-get install python-pyside
              

#### SWIG 2.0

      sudo apt-get install swig2.0
            

#### libzip2

      sudo apt-get install libbz2-1.0 libbz2-dev
            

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
      make install
            

#### Expat

      sudo apt-get install libexpat1 libexpat1-dev
            

#### Raptor

      sudo apt-get install libraptor1
            

#### Graphviz

      sudo apt-get install graphviz graphviz-dev
            

### BioPreDyn integrated software suite prototype

First of all the project source code must be checked-out using `Git`.
Open a command shell, navigate to the folder where the `BioPreDyn`
software should be installed and type:

      git clone https://github.com/bmoreau/biopredyn.git
          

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