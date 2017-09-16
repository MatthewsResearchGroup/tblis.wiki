# Overview

**TBLIS** is a library and framework for performing tensor operations, especially tensor contraction, using *native* algorithms. In this context, *native* means that **TBLIS** does not translate tensor operations into matrix operations using the [BLAS](http://netlib.org/blas) libraries. Instead, **TBLIS** uses the philosophy (and certain low-level kernels) of the [BLIS](https://github.com/flame/blis) framework to implement tensor contraction with essentially zero overhead compared to matrix multiplication. **TBLIS** also aims to offer a convenient C++ interface for tensors and tensor operations, as well as a stable C interface with high portability.

## Related Work

Springer and Bientinesi have concurrently developed a similar algorithm for native tensor contraction, [GETT](https://github.com/HPAC/tccg), as well as highly-optimized implementations of other tensor operations such as tensor transposition in the [HPTT](https://github.com/springer13/hptt) library.

# Contents
1. [Building and Installing](Building)
1. [Tensor Operations](Tensor-Operations)
1. [Using the C Interface](C-Interface)
1. [MArray](MArray)
1. [Using the C++ Interface](CXX-Interface)
1. [How TBLIS Works](Implementation)
1. [Research](Research)
1. [Funding](Funding)