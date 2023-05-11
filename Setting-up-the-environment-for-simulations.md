This sets up the environment on JLSE for work using ML to tune QoS classes

### 1. Add relevant modules to the environment
Run these commands and add add them to ~/.bashrc
```console
# JLSE
module purge
module use /soft/modulefiles
module load openmpi/2.1.6-gcc
module load cmake
module load spack
module load boost

# BEBOP
module load  gcc/8.2.0-xhxgy33
module load openmpi  
module load cmake  
module load boost/1.76.0-yunfh5k

# Local machine
// install gcc
// install g++
// install flex
// install bison
// install cmake
// install git
// install openmpi
// install boost
```
### 2. Install ROSS
```
git clone http://github.com/carothersc/ROSS.git
cd ROSS
mkdir build
cd build
ARCH=x86_64 CC=mpicc CXX=mpicxx cmake -DCMAKE_INSTALL_PREFIX=/gpfs/jlse-fs0/users/kabrown/dl-qos ../
make -j 4
make install
```

### 3. Install ARGOBOTS
```
git clone https://github.com/pmodels/argobots.git
cd argobots/
./autogen.sh
mkdir build
cd build
../configure --prefix=/gpfs/jlse-fs0/users/kabrown/dl-qos
make -j 4
make install
```

### 4. Install SWM
```
git clone git@github.com:kevinabrown/SWM-workloads-fork.git
cd SWM-workloads-fork/
git checkout kevin-updates
cd swm
./prepare.sh
mkdir build
cd build

# JLSE
../configure --prefix=/gpfs/jlse-fs0/users/kabrown/dl-qos

# BEBOP
../configure --prefix=/home/kabrown/opt/swm-intel --with-boost=/gpfs/fs1/software/centos7/spack-latest/opt/spack/linux-centos7-x86_64/gcc-8.2.0/boost-1.76.0-yunfh5k

make -j 4
make install
```

### 5. Install CODES
```
git clone git@github.com:kevinabrown/codes.git
git checkout kevin-dl-and-qos
./prepare.sh
mkdir build
cd build

# JLSE
../configure --with-online=/gpfs/jlse-fs0/users/kabrown/dl-qos --with-boost PKG_CONFIG_PATH=/gpfs/jlse-fs0/users/kabrown/dl-qos/lib/pkgconfig --prefix=/gpfs/jlse-fs0/users/kabrown/dl-qos CC=mpicc CXX=mpicxx CFLAGS=-g

# BEBOP
../configure  --with-online=/home/kabrown/opt/swm-intel --with-boost=/gpfs/fs1/software/centos7/spack-latest/opt/spack/linux-centos7-x86_64/gcc-8.2.0/boost-1.76.0-yunfh5k --prefix=/home/kabrown/opt/codes-dev-routing CC=mpicc CXX=mpicxx CFLAGS=-g

make -j 4
make install
```

