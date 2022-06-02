There are quirks with builds on any system, such as uncertainty on which mpi and compiler to use, not to mention cmake and lapack. Here's a quick set of options that should work for you. 

## Modules (recommended)

To build Amanzi we need cmake, a compiler (e.g, gcc, clang), and an MPI (e.g., openmpi, mpich, etc.).  There are a lot of options here so not sure how to find the right one.  We'll start with something that looks standard, and see what happens.

    module load cmake/3.20.6
    module load gcc/11.2.0
    module load openmpi/4.0.4/gcc-11.2.0


Finally we need a python3 in our path, so load 

   module load Anaconda3/2019.10

This leads to

    numa(155)$ module list
    Currently Loaded Modulefiles:
    1) cmake/3.20.6   2) gcc/11.2.0   3) openmpi/4.0.4/gcc-11.2.0   4) Anaconda3/2019.10[moulton@cn622 richards]$ module list

## Build with bootstrap.sh
Quickstart by building the TPLs and Amanzi in place, where you cloned the repo,

    cd <PATH-TO-AMANZI-REPO>
    ./bootstrap.sh \
       --enable-shared        \
       --opt                  \
       --parallel=16          \
       --enable-geochemistry  \
       --disable-structured   \
       --with-mpi=${MPI_HOME}

## Run the tests


Assuming all the tests passed, you can move on to running some examples.

## Running the tutorial problem

To see if things are working lets try the tutorial problem,

    doc/tutorial/richards
    mpiexec -n 4 ../../../install/amanzi/bin/amanzi --xml_file=dvz_3_layer_2d-isv2.xml

This should run and produce output with iteration information for each time step, starting with the steady-state spinup from 0-1956, dumping of waste from 1956 to 1959 or so, and then long term plume evolution from 1959 - 3000.  After about 20 minutes you should see a summary table like this one: