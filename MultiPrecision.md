## Using arbitrary multi precision types in the integration engine

It is now possible to use arbitrary floating point types in the **CppTransport** integration engine. This can be useful for models that require high precision, or that use functions that generate exponentially large values and overflow the range of a standard `double`.

The easiest way to use such types is via the [Boost.Multiprecision](http://www.boost.org/doc/libs/release/libs/multiprecision/doc/html/index.html) wrapper. As an example, consider what is required to use the [MPFR C++ library](http://www.holoborodko.com/pavel/mpfr). This is itself a wrapper for the [GNU MPFR library](http://www.mpfr.org) which is based on [GMP](https://gmplib.org).

As an example we will use a type containing 50 digits of floating-point precision. To do this we import [Boost.Multiprecision](http://www.boost.org/doc/libs/release/libs/multiprecision/doc/html/index.html) and construct a version of its `number` class specialized to the MPFR C++ backend.
```C++
#include "boost/multiprecision/mpfr.hpp"

using mpfr50 = boost::multiprecision::number< boost::multiprecision::mpfr_float_backend<50>, boost::multiprecision::et_off >;
```
Notice that [Boost.Multiprecision's](http://www.boost.org/doc/libs/release/libs/multiprecision/doc/html/index.html) **expression templates** feature must be **disabled**. **CppTransport** will not currently compile using this option; this may be fixed in future releases.

**CppTransport** assumes that any mathematical functions it requires will be available in the `std` namespace. We also require `std::isnan` and `std::isinf` to check for numerical issues during integration. But by default there will be no overloads for these functions that accept the `mpfr50` type. This is easily fixed by importing suitable symbols from [Boost.Multiprecision](http://www.boost.org/doc/libs/release/libs/multiprecision/doc/html/index.html) into the `std` namespace.
```C++
namespace std
  {
    
    using boost::multiprecision::sqrt;
    using boost::multiprecision::log;
    using boost::multiprecision::pow;
    using boost::multiprecision::exp;

    using boost::multiprecision::abs;
    using boost::multiprecision::sinh;
    using boost::multiprecision::cosh;
    using boost::multiprecision::tanh;
    
    bool isnan(const mpfr50& x) { return boost::math::isnan(x); }
    bool isinf(const mpfr50& x) { return boost::math::isinf(x); }
    mpfr50 max(const mpfr50& a, const mpfr50& b) { return (a < b) ? b : a; }

  }
```
Finally, we need to provide a specialization for `transport::data_type_name<>()`, which should return the name of the type to be embedded in reports:
```C++
#include <CppTransport implementation file>

namespace transport
  {
    
    template <>
    inline std::string data_type_name<mpfr50>() { return std::string{"boost::multiprecision::mpfr_float_50 without expression templates"}; }
    
  }
```
Notice that we should populated `std::` with symbols _before_ `#include`ing the **CppTransport** implementation file, but provide the `transport::data_type_name<>()` specialization _afterwards_. This is so that the generic template declaration for `data_type_name<>()` is seen before we attempt to specialize it.

It is now possible to proceed as usual, with `mpfr50` as the name of the floating point type used in the integrator. For example,
```C++
using DataType = mpfr50;
using StateType = std::vector<DataType>;

int main(int argc, char* argv[])
  {
    // create task manager instance
    transport::task_manager<DataType> mgr(argc, argv);
    
    // create model instance
    auto model = mgr.create_model< transport::gelaton_mpi<DataType, StateType> >();
    
    // write tasks to repository
    mgr.add_generator([=](transport::repository<DataType>& repo) -> void { write_tasks(repo, model.get()); });
    
    // hand off control to task manager
    mgr.process();
    
    return(EXIT_SUCCESS);
  }
```

To link you will need to locate the [MPFR C++](http://www.holoborodko.com/pavel/mpfr) library in the CMake build script. There is no official CMake `Find` module for this purpose, but various versions of an unofficial one are used in some GitHub projects:

* [CMake script 1; BSD 3-clause license](https://github.com/elemental/Elemental/blob/master/cmake/modules/FindMPFR.cmake)
* [CMake script 2; BSD 3-clause license](https://gitlab.math.ethz.ch/NumCSE/NumCSE/blob/a558b00c3adac305a3de95a05fd26d3265e733e2/CMake/Modules/FindMPFR.cmake)