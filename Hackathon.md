Design work for the OLCF Hackathon in October 2018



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