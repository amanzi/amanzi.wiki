# Amanzi on Darwin (CPUs)

There are a couple of quirks with builds on Darwin, including uncertainty on which mpi and compiler to use, and trouble with setting the runtime path in the shared libraries - meaning we need to set the LD_LIBRARY_PATH after we build. 

## Login

    ssh <moniker>@darwin.lanl.gov

A few tricks here if you have a PIV instead of a cryptocard (see LANL-internal FAQ [PIV-ssh](https://darwin.lanl.gov/doku.php?id=piv#ssh))

## Allocation for Building and Running

Darwin is an experimental heterogeneous cluster with a large number of partitions.  Initially we can use the general intel Xeon partitions, e.g., 

    salloc -p general -C cpu_family:haswell

will give us a node to build and run on.  To see a complete [list of partitions](https://darwin.lanl.gov/doku.php?id=tutorial:partitions) (LANL-Internal).

## Modules (recommended)

To build Amanzi we need cmake, a compiler (e.g, gcc, clang), and an MPI (e.g., openmpi, mpich, etc.).  There are a lot of options here so not sure how to find the right one.  We'll start with something that looks standard, and see what happens.

    module load cmake/3.17.3
    module load openmpi/4.1.1-gcc_10.3.0

leads to

    [moulton@cn622 richards]$ module list
    Currently Loaded Modulefiles:
       1) cmake/3.17.3               2) gcc/10.3.0                 3) openmpi/4.1.1-gcc_10.3.0

## Build with bootstrap.sh
Quickstart by building the TPLs and Amanzi in place, where you cloned the repo,

    cd <PATH-TO-AMANZI-REPO>
    ./bootstrap.sh \
       --enable-shared        \
       --opt                  \
       --parallel=16          \
       --enable-geochemistry  \
       --disable-structured   \
       --with-mpi=${MPI_ROOT} \
       --blas-vendor=OpenBLAS

Where I've added the --blas-vendor option to avoid a problem with FindLAPACK.cmake on Darwin. 

## Setting LD_LIBRARY_PATH

We install shared libraries in a few places, so we are adding several paths to the LD_LIBRARY_PATH environment variable.  To simplify this a little we set an environment variable to store the parent directory first, 

    export AMANZI_TPLS_INSTALL_DIR=/home/moulton/amanzi/repos/amanzi-master/install/tpls

then add the paths to an intermediate variable, 

    export AMANZI_LD_LIBRARY_PATH=${AMANZI_TPLS_INSTALL_DIR}/lib:${AMANZI_TPLS_INSTALL_DIR}/lib64:${AMANZI_TPLS_INSTALL_DIR}/SEACAS/lib:${AMANZI_TPLS_INSTALL_DIR}/petsc-3.13/lib:${AMANZI_TPLS_INSTALL_DIR}/trilinos-13-0-afc4e525/lib

then combine with the current LD_LIBRARY_PATH:

    export LD_LIBRARY_PATH=${AMANZI_LD_LIBRARY_PATH}:${LD_LIBRARY_PATH}

## Running the tutorial problem

To see if things are working lets try the tutorial problem,

    doc/tutorial/richards
    mpiexec -n 4 ../../../install/amanzi/bin/amanzi --xml_file=dvz_3_layer_2d-isv2.xml

This should run and produce output with iteration information for each time step, starting with the steady-state spinup from 0-1956, dumping of waste from 1956 to 1959 or so, and then long term plume evolution from 1959 - 3000.  After about 20 minutes you should see a summary table like this one:

    Amanzi::SIMULATION_SUCCESSFUL
   
    **********************************************************
    ***                   Timing Summary                   ***
    **********************************************************

    Full Simulation............... completed in avg=1230.53, min=1221.85, max=1233.44 seconds.
    Geometric Model creation...... completed in avg=0, min=0, max=0 seconds.
    Mesh creation................. completed in avg=7.9825, min=7.98, max=7.99 seconds.
