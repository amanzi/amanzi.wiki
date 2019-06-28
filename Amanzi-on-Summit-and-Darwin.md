In this page we will cover the installation process of Amanzi on Summit and Darwin. 
The aim is to use the GPU with Kokkos. 

## Summit: 

### Modules and environment variables

```{engine='bash'}
module load lsf-tools
module load git 
module load cmake 
module load gcc/6.4.0
module load netlib-lapack
module load cuda/10.1.105
module load spectrum-mpi/.10.2.0.11-20190201

export CUDA_LAUNCH_BLOCKING=1               # Used to compile with CUDA support (also needed during runtime)
export CUDA_MANAGED_FORCE_DEVICE_ALLOC=1    # Used to compile with CUDA support (also needed during runtime)
``` 

| **WARNING**: There is a conflict during installation of Trilinos for newer versions of GCC. |
| ---- |

### Installation 

The boostrap should cover the addition of flags for the installation of both Trilinos and Amanzi. 
Example of script I am currently using for development: 

```{engine='bash'}
./bootstrap.sh \
    --debug \
    --relwithdebinfo_tpls \
    --debug_trilinos \
    --parallel=20 \
    --with-mpi="/autofs/nccs-svm1_sw/summit/.swci/1-compute/opt/spack/20180914/linux-rhel7-ppc64le/gcc-6.4.0/spectrum-mpi-10.2.0.11-20190201-6p364zmj3lab7ezyc4prkmm4gogxf5om" \
    --amanzi-install-prefix=~/local/amanzi \
    --disable-structured \
    --disable-stk_mesh \
    --disable-petsc \
    --disable-alquimia \
    --disable-physics \
    --arch="Summit" 
```

| **WARNING**: Some parts of Amanzi may still not compile, this is a WIP |
| ---- |

### Development + Run 

Be sure to have the previous environment variables set to be able to run on GPU. 
