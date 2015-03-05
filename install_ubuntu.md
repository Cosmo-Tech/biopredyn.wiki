Ubuntu 11.10 and later / Debian 7.x (32-bit)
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
      sudo apt-get install python-pyside
      sudo pip install bioservices

#### SWIG 2.0

      sudo apt-get install swig2.0

#### Doxygen

      sudo apt-get install doxygen
            
#### CLAPACK

      sudo apt-get install liblapack-dev libatlas-dev libatlas3gf-base
            
#### Expat

      sudo apt-get install libexpat1 libexpat1-dev
            
#### Raptor

      sudo apt-get install libraptor1 libraptor1-dev
            
### BioPreDyn integrated software suite prototype

First of all the project source code must be checked-out using `Git`.
Open a command shell, navigate to the folder where the `BioPreDyn`
software should be installed and type:

      git clone https://github.com/TheCoSMoCompany/biopredyn.git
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

Ubuntu 11.10 and later / Debian 7.x (64-bit)
---------------

### Dependencies
The procedure is the same as for the 32-bit architecture, except for
the following libraries.

#### CLAPACK
On 64-bit architecture, ```liblapack-pic``` must be installed instead
of ```liblapack-dev```:

      sudo apt-get install liblapack-pic libatlas-dev libatlas3gf-base

#### Expat
On 64-bit architecture, ```libexpat``` must be recompiled with the
```-fPIC``` flag. To do so, open a command prompt in a folder where
source code will be downloaded and type:

      apt-get source libexpat1-dev
      cd expat-2.1.0
      ./configure --with-pic
      make
      sudo make install
            
#### Raptor
The same has to be done with ```libraptor```:

      apt-get source libraptor1-dev
      cd raptor_1.4.21
      ./configure --with-pic
      make
      sudo make install

### BioPreDyn integrated software suite prototype
Follow the same instructions as for the 32-bit architecture.