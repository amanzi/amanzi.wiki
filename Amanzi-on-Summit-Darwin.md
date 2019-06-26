In this page we will cover the installation process of Amanzi on Summit and Darwin. 
The aim is to use the GPU with Kokkos. 

## Summit: 

### Modules 

```{engine='bash'}
module load lsf-tools
module load git 
module load cmake 
module load gcc/6.4.0
module load netlib-lapack
module load cuda/10.1.105
``` 

| **WARNING**: There is a conflict during installation of Trilinos for newer versions of GCC. |
| ---- |

### Installation 

The boostrap should cover the addition of flags for the installation of both Trilinos and Amanzi. 

| **WARNING**: Some parts of Amanzi may still not compile, this is a WIP |
| ---- |

### Development + Run 

The installation sets some environment variables and especially MPI if it is installed using boostrap. 
In order to run the test after logout/login the variables must be set manually. 
They can be placed in your .bash_profile file for more convenience.  

- Path and libraries for MPI **(!)** This is an example, the path may not be correct for your configuration
```{engine='bash'}
export PATH=$PATH:~/amanzi/install/tools/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/amanzi/install/tools/lib
```
- The default compiler used by NVCC in Kokkos must point to the mpicxx used for installation:
```{engine='bash'}
export NVCC_WRAPPER_DEFAULT_COMPILER=~/amanzi/install/tools/bin/mpicxx
```
- Some environment variables used by Kokkos to run on GPU
```{engine='bash'}
export CUDA_LAUNCH_BLOCKING=1
export CUDA_MANAGED_FORCE_DEVICE_ALLOC=1
```
