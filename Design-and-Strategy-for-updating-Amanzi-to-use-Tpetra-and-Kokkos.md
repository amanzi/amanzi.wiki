# Sub-tasks for Task 4 of ExaSheds:

- #300 SuperBuild updates to build the right version of Trilinos with the right architecture options (David)
- #301 mesh cache   (Julien) 
- #302 Op data structures   (Ethan w/ Irina)
- #302 Operator::apply  (matrix free)    (Ethan w/ Irina)
- #302 Matrix assembly and SuperMap     (Ethan w/ Irina)
- #303 physics models--> models/functors (can we code generate?)  (Ethan)
- #304 PKs --> Kokkos friendly PKs (e.g. ErrorNorm(), limiters/globalization/upwinding) (Ethan)
- #305 evaluators --> Kokkos enabled evaluators (can we standardize through templates?)   (Ethan & Julien)
- #306 multi-model evaluators --> Kokkos enabled multi-model evaluator  (Julien)
- #307 multi-function on meshes --> Kokkos multi-function on meshes (Julien)
- #308 preconditioning / linear solvers  (David w/ Irina)
- #309 iterative solvers, nonlinear solvers, time integration (Ethan)
- #310 kernel fusion / chunking / performance  (Julien as time permits/reach goal)

# Staged prototypes and tests


# Physics Plan
The base set of physics needed for examples for Tasks 4 & 6 are Richards equation in the subsurface and Diffusion Wave equation on the surface.  This requires the following PKs:

- `$ATS_SRC_DIR/src/pks/flow/richards`
- `$ATS_SRC_DIR/src/pks/flow/overland_pressure`
- `$ATS_SRC_DIR/src/pks/mpc/mpc_coupled_water`

and the following evaluators:

- functions (constant density, viscosity, piecewise constant porosity, permeability, source terms)
- WRM van Genuchten (saturation, rel perm), upwinded rel perm
- water content
- surface water content
- ponded depth
- overland conductivity, upwinded overland conductivity
- elevation
- slope


# Building Amanzi for Tpetra

NOTE: Currently branch tpetra downloads and builds Trilinos 12.14.  This is not sufficient for our work -- we'll need to be on master.  But SuperBuild has no way of downloading git repos and using them directly (see #300).  In the meantime, you have to start running bootstrap (until it is building trilinos).  Then do the following:

```
cd $AMANZI_TPLS_BUILD_DIR/trilinos
rm -rf trilinos-12-14-1-source trilinos-12-14-1-build
git clone http://github.com/trilinos/Trilinos.git trilinos-12-14-1-source
cd trilinos-12-14-1-build
cmake -C../tmp/trilinos-cache-Release.cmake ../trilinos-12-14-1-source
make -j10
make install
```

Then you can re-run bootstrap to get the rest of the TPLs built and continue to build Amanzi.


## on OSX with Homebrew, this has worked for me...

```
./bootstrap.sh \
    --debug \
    --relwithdebinfo_tpls \
    --debug_trilinos \
    --parallel=8 \
    --tools-mpi=openmpi --with-mpi=/usr/local/Cellar/open-mpi/3.1.3/ \
    --tpl-build-dir=${AMANZI_TPLS_BUILD_DIR} --tpl-install-prefix=${AMANZI_TPLS_DIR} \
    --tpl-config-file=${AMANZI_TPLS_DIR}/share/cmake/amanzi-tpl-config.cmake \
    --amanzi-build-dir=${AMANZI_BUILD_DIR} --amanzi-install-prefix=${AMANZI_DIR} \
    --tpl-download-dir=${ATS_BASE}/amanzi-tpls/Downloads/ \
    --disable-structured \
    --disable-stk-mesh \
    --disable-petsc \
    --disable-alquimia \
    --disable-physics
```

## On Summit, this needs:

```
./bootstrap.sh \
    --debug \
    --relwithdebinfo_tpls \
    --debug_trilinos \
    --parallel=8 \
    --tools-mpi=??? --with-mpi=??? \
    --tpl-build-dir=${AMANZI_TPLS_BUILD_DIR} --tpl-install-prefix=${AMANZI_TPLS_DIR} \
    --tpl-config-file=${AMANZI_TPLS_DIR}/share/cmake/amanzi-tpl-config.cmake \
    --amanzi-build-dir=${AMANZI_BUILD_DIR} --amanzi-install-prefix=${AMANZI_DIR} \
    --tpl-download-dir=${ATS_BASE}/amanzi-tpls/Downloads/ \
    --disable-structured \
    --disable-stk-mesh \
    --disable-petsc \
    --disable-alquimia \
    --disable-physics \
    --arch=Summit                  <---- not implemented!
```

## Running on Ascent (likely Summit as well)

Tell things to use nvcc_wrapper and set CUDA flags appropriately.
```
export OMPI_CXX=${amanzi_base}/amanzi/repos/${reponame}/tools/config/nvcc_wrapper
export CUDA_LAUNCH_BLOCKING=1
export CUDA_MANAGED_FORCE_DEVICE_ALLOC=1
```

```
module load amanzi/kokkos
jsrun -n 1 -g 1 ./state_dag_evaluator
```


-------

# Hackathon Progress

After the week of hacking on the branch `hackathon-operators`, (since merged into `tpetra` branch) we have:

1. Updated Amanzi to a new Trilinos, and added compile time flags to build Trilinos with Cuda enabled.
2. A working mini-app based upon `src/state/test/state_dag` unit test on Tpetra vectors executing on a GPU using Cuda and Cuda UVM.  This was done on `src/state/test/state_dag_evaluator.cc` on the `tpetra` branch
3. Up to state (except vis/checkpoint/observations) but not operators, updated to use `Teuchos::Comm`, `Tpetra::Map`, and `Tpetra::MultiVector` / `Kokkos::View` of vectors.

This effort illuminated a few issues with our current strategies, and a few not-so-clear helper classes which are described and documented below.  The below is a discussion of the issues and a list of tasks to do this in the full source code.

Pointers and typedefs
-----------------------
First, the use of templates in Kokkos and Tpetra suggests the use of typedefs to hide a lot of the scariness from most users, and also to provide the opportunity to swap these in or out later.  In the mini-app, we introduced typedefs of three types:

* `Obj_type`  (i.e. `using MultiVector_type = Tpetra::MultiVector<>;`  # a multivector with `int` indices and `double` values.
* `Obj_type_ptr` (i.e. `using MultiVector_ptr_type = Teuchos::RCP<MultiVector_type>;`)
* `ConstObj_type` (i.e. `using ConstMultiVector_type = const Tpetra::MultiVector<>;`)
* `ConstObj_ptr_type` (i.e. `using ConstMultiVector_ptr_type = Teuchos::RCP<ConstMultiVector_type>;`)

This allows swapping of both object type (i.e. `Tpetra::MultiVector<int,double> --> Tpetra::MultiVector<long long,double>` and pointer type (i.e. Teuchos::RCP --> std::shared_ptr).

These were added in `src/utils/AmanziTypes.hh`

Templates make compilation take longer.  To avoid the impact of this as much as possible, we must be more careful about using forward declarations wherever possible, and only `#include` the header file when absolutely necessary.  Toward this end, we have only included the forward declarations in `AmanziTypes.hh`.  Therefore, when you do more than pass around pointers of these types, you actually have to include the Tpetra file (i.e. in most cc files, but hopefully few hh files.)


Models 
--------
Note this depends upon some template types that are likely defined in DataStructuresTypes or AmanziTypes or somewhere:

```c++
template<class DeviceType>
using output_vector_type = Kokkos::View<double*, DeviceType>;

template<class DeviceType>
using input_vector_type = Kokkos::View<const double*, DeviceType>;
```

This is what a USER would write to do a Model

```c++
template<class DeviceType>
class Model  {
public:
  Model (output_vector_type<DeviceType> G,
	 input_vector_type<DeviceType> G1,
	 Teuchos::ParameterList& params) :
    G (G),
    G1 (G1),
    alpha (params.get ("alpha", 0.0)),
    beta (params.get ("beta", 0.0)),
    gamma (params.get ("gamma", 0.0))
  {}

  KOKKOS_INLINE_FUNCTION void operator() (const int i) const {
    G(i) = G1(i) + alpha * beta + gamma;
  }
    
  class dGdG1 {};
  KOKKOS_INLINE_FUNCTION void operator() (dAdB, const int i) const {
    G(i) = 1.0;
  }

private:
  output_vector_type<DeviceType> G;
  input_vector_type<DeviceType> G1;
  double alpha, beta, gamma;
};
```


Evaluators
------------

This is what a DEVELOPER would write to get an evaluator in...

```c++
// Here's framework function (not for physics developers to write) that
// runs a model on the given device (GPU or CPU).
template<template<class DeviceType> class Model>
void runModel (const std::string& kernelName,
	       Model<DeviceType>& model,
	       const int beg, const int end)
{
  using execution_space = typename DeviceType::execution_space;
  using range = Kokkos::RangePolicy<execution_space, int>;
  Kokkos::parallel_for (kernelName, range (beg, end), model);
}
```




CPU-ONLY Models and evaluators
--------------------------------------

```c++
// Here's framework code for running a CPU-only, sequential model.
template<class ModelType>
void runCpuOnlyModel (const std::string& kernelName,
		      ModelType& model,
		      const int beg, const int end)
{
  for (int i = beg; i < end; ++i) {
    model(i);
  }
}
```


