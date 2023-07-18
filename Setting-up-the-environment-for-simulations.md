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
$ ../configure  --with-online=/home/kabrown/opt/swm-intel --with-boost=/gpfs/fs1/software/centos7/spack-latest/opt/spack/linux-centos7-x86_64/gcc-8.2.0/boost-1.76.0-yunfh5k --prefix=/home/kabrown/opt/codes-dev-routing CC=mpicc CXX=mpicxx CFLAGS=-g

make -j 4
make install
```


### 6. SWM Configuration
```

# If SWMs are installed to /gpfs/jlse-fs0/users/kabrown/dl-qos, the following should be noted.
# SWM application configuration files are installed in /gpfs/jlse-fs0/users/kabrown/dl-qos

$ ls /gpfs/jlse-fs0/users/kabrown/dl-qos/share
allreduce256_workload.json  example.json  incast.json		 layered_allbcast.json	      milc_skeleton.json	 periodic_aggressor.json  workload1.json
allreduce32_workload.json   incast1.json  lammps_workload1.json  many_to_many_workload1.json  skeleton.json		  workload.json
allreduce_workload.json     incast2.json  lammps_workload.json	 many_to_many_workload.json   spread_workload.json

# "size" indicates the number of processes (or ranks) for the skeleton application
$ cat milc_skeleton.json
{
"jobs" : {
        "dll_path": "${FABSIM_APPS_PATH}/dll/milc.so",
        "size": 36,
        "cfg": {
            "app": "milc",
            "iteration_cnt": 100,
            "compute_delay": 100,
            "dimension_cnt": 4,
            "dimension_sizes": [2,2,3,3],
            "msg_size": 497664,
            "max_dimension_distance": 1,
            "randomize_communication_order": false,
        "cpu_freq" : 4e9
       }
    }
}

# Along with the network configurations, the following workload configurations are specified when running the simulations
# 1: workload config - specifies the list of applications or traffic patterns. Each line specifies a workload (work.load in the example)
# 2: allocation config - specifies the rank-node allocation mapping. Each line specifies a mapping for the workload on the corresponding line in the workload config file (alloc.conf in the example)

$ /gpfs/jlse-fs0/users/kabrown/dl-qos/bin/model-net-mpi-replay --synch=1 --workload_type=online \
    --workload_conf_file=/home/kevin/workspace/experiments/workloads/work.load \
    --alloc_file=/home/kevin/workspace/experiments/workloads/alloc.conf \
    --lp-io-dir=/home/kevin/workspace/experiments/test/riodir --lp-io-use-suffix=1 \
    -- /home/kevin/workspace/experiments/net/kb.dfdally-72-par.conf \
    &>> /home/kevin/workspace/experiments/test/milc36.rand.out


# For workload config 
#   1st column: number of ranks
#   2nd column: name of job (SWM name or synthetic pattern name)
#   3rd column: default qos level of job (not applicable for all CODES branches/forks)
#   4th column: default injection rate if the job is synthetic traffic pattern (not applicable for all CODES branches/forks)
$ cat /home/kevin/workspace/experiments/workloads/work.load
36 milc 0 0.0000

# For allocation config 
#   Each number represents a terminal id. The position of the number on the line indicates the rank assigned to that terminal. In the following, rank 0 will run on terminal 42.
$ cat /home/kevin/workspace/experiments/workloads/alloc.conf
42 41 31 10 57 20 0 40 66 64 4 22 33 58 37 59 47 43 54 50 14 35 44 16 63 56 36 30 19 51 27 34 17 29 53 60


# To run a workload with multiple jobs, specify each job on a different line. Synthetic pattern names are specified in src/network-workloads/model-net-mpi-replay.c

```


