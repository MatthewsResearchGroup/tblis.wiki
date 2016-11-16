# Overview

The **TBLIS** [C interface](C Interface) is complicated by requiring explicit user specification and management of tensor layouts, generic typing, etc. The C++ interface is designed to streamline this process by providing convenient tensor, matrix, and vector *container* and *view* objects. **TBLIS** containers behave similarly to STL containers in that they own the tensor/matrix/vector data and handle allocation and deallocation based on the container lifetime. Views offer a similar interface for accessing the underlying data, but do not imply ownership and are relatively lightweight. View come in two flavors: `const_view`s that do not allow modification of the underlying data (but can be shifted, resized, etc.), and non-const `view`s, that do allow modification. Container and view objects are templated over the underlying data type.

### Tensor, Matrix, and Vector Objects

| Object Type | Tensor | Matrix | Vector |
| ----------- | ------ | ------ | ------ |
| container   | `tensor<T,Allocator=...>` | `matrix<T,Allocator=...>` | `row<T,Allocator=...>` |
| const view | `const_tensor_view<T>` | `const_matrix_view<T>` | `const_row_view<T>` |
| non-const view | `tensor_view<T>` | `matrix_view<T>` | `row_view<T>` |

# C++ Interface for Tensor Operations

The six basic [tensor operations](Tensor Operations) (and their matrix and vector counterparts) are accessible via:

<table>
<tr><th>Operation</th><th>Interface</th></tr>
<tr><td>add</td><td><pre lang="C++">
template &lt;typename T&gt;
void add(T alpha, const_row_view&lt;T&gt; A, T beta, row_view&lt;T&gt; B);

template &lt;typename T&gt;
void add(tblis::single,
         T alpha, const_row_view&lt;T&gt; A, T beta, row_view&lt;T&gt; B);

template &lt;typename T&gt;
void add(const communicator& comm,
         T alpha, const_row_view&lt;T&gt; A, T beta, row_view&lt;T&gt; B);

template &lt;typename T&gt;
void add(T alpha, const_matrix_view&lt;T&gt; A, T beta, matrix_view&lt;T&gt; B);

template &lt;typename T&gt;
void add(tblis::single,
         T alpha, const_matrix_view&lt;T&gt; A, T beta, matrix_view&lt;T&gt; B);

template &lt;typename T&gt;
void add(const communicator& comm,
         T alpha, const_matrix_view&lt;T&gt; A, T beta, matrix_view&lt;T&gt; B);

template &lt;typename T&gt;
void add(T alpha, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
         T  beta,       tensor_view&lt;T&gt; B, const label_type* idx_B);

template &lt;typename T&gt;
void add(tblis::single,
         T alpha, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
         T  beta,       tensor_view&lt;T&gt; B, const label_type* idx_B);

template &lt;typename T&gt;
void add(const communicator& comm,
         T alpha, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
         T  beta,       tensor_view&lt;T&gt; B, const label_type* idx_B);</pre></td></tr>

<tr><td>dot</td><td><pre lang="C++">
template &lt;typename T&gt;
void dot(const_row_view&lt;T&gt; A, const_row_view&lt;T&gt; B, T& result);

template &lt;typename T&gt;
void dot(tblis::single,
         const_row_view&lt;T&gt; A, const_row_view&lt;T&gt; B, T& result);

template &lt;typename T&gt;
void dot(const communicator& comm,
         const_row_view&lt;T&gt; A, const_row_view&lt;T&gt; B, T& result);

template &lt;typename T&gt;
T dot(const_row_view&lt;T&gt; A, const_row_view&lt;T&gt; B);

template &lt;typename T&gt;
T dot(tblis::single,
      const_row_view&lt;T&gt; A, const_row_view&lt;T&gt; B);

template &lt;typename T&gt;
T dot(const communicator& comm,
      const_row_view&lt;T&gt; A, const_row_view&lt;T&gt; B);

template &lt;typename T&gt;
void dot(const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B, T& result);

template &lt;typename T&gt;
void dot(tblis::single,
         const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B, T& result);

template &lt;typename T&gt;
void dot(const communicator& comm,
         const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B, T& result);

template &lt;typename T&gt;
T dot(const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B);

template &lt;typename T&gt;
T dot(tblis::single,
      const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B);

template &lt;typename T&gt;
T dot(const communicator& comm,
      const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B);

template &lt;typename T&gt;
void dot(const_tensor_view&lt;T&gt; A, const label_type* idx_A,
         const_tensor_view&lt;T&gt; B, const label_type* idx_B, T& result);

template &lt;typename T&gt;
void dot(tblis::single,
         const_tensor_view&lt;T&gt; A, const label_type* idx_A,
         const_tensor_view&lt;T&gt; B, const label_type* idx_B, T& result);

template &lt;typename T&gt;
void dot(const communicator& comm,
         const_tensor_view&lt;T&gt; A, const label_type* idx_A,
         const_tensor_view&lt;T&gt; B, const label_type* idx_B, T& result);

template &lt;typename T&gt;
T dot(const_tensor_view&lt;T&gt; A, const label_type* idx_A,
      const_tensor_view&lt;T&gt; B, const label_type* idx_B);

template &lt;typename T&gt;
T dot(tblis::single,
      const_tensor_view&lt;T&gt; A, const label_type* idx_A,
      const_tensor_view&lt;T&gt; B, const label_type* idx_B);

template &lt;typename T&gt;
T dot(const communicator& comm,
      const_tensor_view&lt;T&gt; A, const label_type* idx_A,
      const_tensor_view&lt;T&gt; B, const label_type* idx_B);</pre></td></tr>

<tr><td>reduce</td><td><pre lang="C++">
template &lt;typename T&gt;
void reduce(reduce_t op, const_row_view&lt;T&gt; A, T& result, len_type& idx);

template &lt;typename T&gt;
void reduce(tblis::single,
            reduce_t op, const_row_view&lt;T&gt; A, T& result, len_type& idx);

template &lt;typename T&gt;
void reduce(const communicator& comm,
            reduce_t op, const_row_view&lt;T&gt; A, T& result, len_type& idx);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(reduce_t op, const_row_view&lt;T&gt; A);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(tblis::single,
                             reduce_t op, const_row_view&lt;T&gt; A);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(const communicator& comm,
                             reduce_t op, const_row_view&lt;T&gt; A);

template &lt;typename T&gt;
void reduce(reduce_t op, const_matrix_view&lt;T&gt; A, T& result, len_type& idx);

template &lt;typename T&gt;
void reduce(tblis::single,
            reduce_t op, const_matrix_view&lt;T&gt; A, T& result, len_type& idx)

template &lt;typename T&gt;
void reduce(const communicator& comm,
            reduce_t op, const_matrix_view&lt;T&gt; A, T& result, len_type& idx);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(reduce_t op, const_matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(tblis::single,
                             reduce_t op, const_matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(const communicator& comm,
                             reduce_t op, const_matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void reduce(reduce_t op, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
            T& result, len_type& idx);

template &lt;typename T&gt;
void reduce(tblis::single, reduce_t op,
            const_tensor_view&lt;T&gt; A, const label_type* idx_A,
            T& result, len_type& idx);

template &lt;typename T&gt;
void reduce(const communicator& comm, reduce_t op,
            const_tensor_view&lt;T&gt; A, const label_type* idx_A,
            T& result, len_type& idx);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(reduce_t op,
                             const_tensor_view&lt;T&gt; A, const label_type* idx_A);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(tblis::single, reduce_t op,
                             const_tensor_view&lt;T&gt; A, const label_type* idx_A);

template &lt;typename T&gt;
std::pair&lt;T,len_type&gt; reduce(const communicator& comm, reduce_t op,
                             const_tensor_view&lt;T&gt; A, const label_type* idx_A);</pre></td></tr>

<tr><td>scale</td><td><pre lang="C++">
template &lt;typename T&gt;
void scale(T alpha, row_view&lt;T&gt; A);

template &lt;typename T&gt;
void scale(tblis::single, T alpha, row_view&lt;T&gt; A);

template &lt;typename T&gt;
void scale(const communicator& comm, T alpha, row_view&lt;T&gt; A);

template &lt;typename T&gt;
void scale(T alpha, matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void scale(tblis::single, T alpha, matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void scale(const communicator& comm, T alpha, matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void scale(T alpha, tensor_view&lt;T&gt; A, const label_type* idx_A);

template &lt;typename T&gt;
void scale(tblis::single,
           T alpha, tensor_view&lt;T&gt; A, const label_type* idx_A);

template &lt;typename T&gt;
void scale(const communicator& comm,
           T alpha, tensor_view&lt;T&gt; A, const label_type* idx_A);</pre></td></tr>

<tr><td>set</td><td><pre lang="C++">
template &lt;typename T&gt;
void set(T alpha, row_view&lt;T&gt; A);

template &lt;typename T&gt;
void set(tblis::single, T alpha, row_view&lt;T&gt; A);

template &lt;typename T&gt;
void set(const communicator& comm, T alpha, row_view&lt;T&gt; A);

template &lt;typename T&gt;
void set(T alpha, matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void set(tblis::single, T alpha, matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void set(const communicator& comm, T alpha, matrix_view&lt;T&gt; A);

template &lt;typename T&gt;
void set(T alpha, tensor_view&lt;T&gt; A, const label_type* idx_A);

template &lt;typename T&gt;
void set(tblis::single,
         T alpha, tensor_view&lt;T&gt; A, const label_type* idx_A);

template &lt;typename T&gt;
void set(const communicator& comm,
         T alpha, tensor_view&lt;T&gt; A, const label_type* idx_A);</pre></td></tr>

<tr><td>mult</td><td><pre lang="C++">
template &lt;typename T&gt;
void mult(T alpha, const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B,
          T beta, matrix_view&lt;T&gt; C);

template &lt;typename T&gt;
void mult(tblis::single,
          T alpha, const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B,
          T beta, matrix_view&lt;T&gt; C);

template &lt;typename T&gt;
void mult(const communicator& comm,
          T alpha, const_matrix_view&lt;T&gt; A, const_matrix_view&lt;T&gt; B,
          T beta, matrix_view&lt;T&gt; C);

template &lt;typename T&gt;
void mult(T alpha, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
                   const_tensor_view&lt;T&gt; B, const label_type* idx_B,
          T  beta,       tensor_view&lt;T&gt; C, const label_type* idx_C);

template &lt;typename T&gt;
void mult(tblis::single,
          T alpha, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
                   const_tensor_view&lt;T&gt; B, const label_type* idx_B,
          T  beta,       tensor_view&lt;T&gt; C, const label_type* idx_C);

template &lt;typename T&gt;
void mult(const communicator& comm,
          T alpha, const_tensor_view&lt;T&gt; A, const label_type* idx_A,
                   const_tensor_view&lt;T&gt; B, const label_type* idx_B,
          T  beta,       tensor_view&lt;T&gt; C, const label_type* idx_C);</pre></td></tr>
</table>

The functions which take a `const communicator&` argument are parallelized over the given `tblis::communicator` (which is an alias of `tci::communicator`). See the [Threading](Threading) section for more details. Functions which take the global value `tblis::single` are single-threaded. The remaining functions are parallelized automatically over the current requested number of threads.

# Containers and Views

Tensor (and matrix and vector) containers allocated data for the tensor upon construction or reinitialization, and deallocate the data when they are destroyed. Containers are also templated over the base data type and an optional STL-style allocator. The possible tensor constructors and reinitializers are:

1.  `tensor<T,Alloc>()`

    `void reset()`

    Create an empty tensor. The tensor data should not be dereferenced. The object can be later reinitialized.

2.  `template <typename OAlloc> tensor<T,Alloc>(const tensor<T,OAlloc>& other, Layout layout=DEFAULT)`

    `template <typename OAlloc> void reset(const tensor<T,OAlloc>& other, Layout layout=DEFAULT)`

3.  `tensor<T,Alloc>(tensor<T,Alloc>&& other)`

    `void reset(tensor<T,Alloc>&& other)`

    Copy (2) or move from (3) another tensor. When copying, the layout (see below) of the new tensor can be specified, which need not be the same as in the original tensor. If no layout is given it is inherited from the original tensor.

4.  `tensor<T,Alloc>(const tensor_view<T>& other, Layout layout=DEFAULT)`

    `void reset(const tensor_view<T>& other, Layout layout=DEFAULT)`

5.  `tensor<T,Alloc>(const const_tensor_view<T>& other, Layout layout=DEFAULT)`

    `void reset(const const_tensor_view<T>& other, Layout layout=DEFAULT)`

    Copy the data referenced by a tensor view, optionally specifying the layout of the new tensor. If no layout is given the default (either `ROW_MAJOR` or `COLUMN_MAJOR`) is used.

6.  `template <typename U> explicit tensor<T,Alloc>(const std::vector<U>& len, const T& val=T(), Layout layout=DEFAULT)`

    `template <typename U> void reset(const std::vector<U>& len, const T& val=T(), Layout layout=DEFAULT)`

    Create a tensor with index lengths from the supplied `std::vector` of any integral type. The lengths may be given as an initializer list, which is implicitly converted. The number of dimensions is assumed from the length of the vector. The tensor is filled with the specified value, and laid out according to the specified data layout. The layout `ROW_MAJOR` specifies generalized row-major storage, in which the last index has a unit stirdes. The layout `COLUMN_MAJOR` specifies generalized column-major storage, in which the first index has a unit stride. The layout `DEFAULT` specifies one of these layouts based on configuration parameters.

7. `template <typename U> tensor<T,Alloc>(const std::vector<U>& len, tblis::uninitialized, Layout layout=DEFAULT)`

   `template <typename U> void reset(const std::vector<U>& len, tblis::uninitialized, Layout layout=DEFAULT)`

    Create a tensor as in (6), but do not initialize the tensor data.

Tensor containers support a range of accessor and data manipulation operations:

*   `tensor<T,Alloc>& operator=(const tensor_view<T>& other)`

    `tensor<T,Alloc>& operator=(const const_tensor_view<T>& other)`

    `template <typename OAlloc> tensor<T,Alloc>& operator=(const tensor<T,OAlloc>& other)`

    Copy the data from the given tensor or view into the current tensor. The number and length of the tensor dimensions must match; use `reset` or `resize` to reinitialize or resize a tensor.

*   `tensor<T,Alloc>& operator=(const T& value)`

    Fill the tensor with the specified value.

*   `template <typename U> void resize(const std::vector<U>& len, const T& val=T())`

    Resize the tensor dimensions. The number of dimensions must be the same before and after. New elements created when the tensor is enlarged are filled with the given value.

*   `void push_back(const T& x)`

    For one-dimensional tensors (which are distinct from vector objects described below), push the specific value on to the end of the tensor, increasing the length by one.

*   `void pop_back()`

    For one-dimensional tensors, pop a value off the end of the tensor, decreasing the size by one.

*   `void push_back(unsigned dim, const tensor_view<T>& x)`

    `void push_back(unsigned dim, const const_tensor_view<T>& x)`

    `template <typename OAlloc> void push_back(unsigned dim, const tensor<T,OAlloc>& x)`

    For `n`-dimensional tensors, append the data from given `n-1`-dimensional tensor or view at the end of the specified dimension. The length in this dimension is increased by one. The lengths of all other dimensions must match between the given tensor or view and the target tensor.

*   `void pop_back(unsigned dim)`

    For `n`-dimensional tensors, remove the `n-1`-dimensional slice at the end of the specified dimension. The length in this dimension is decreased by one.

*   `template <typename U> tensor_view<T> permuted(const std::vector<U>& perm)`

    `template <typename U> const_tensor_view<T> permuted(const std::vector<U>& perm) const`

    Return a const or non-const view of the tensor data, with the indices permuted according to `perm`, which may either be a `std::vector` or initializer list. The size of `perm` must equal the number of dimensions. After permutation, dimension `i` becomes dimension `perm[i]`. Note that the tensor data is not touched, only the layout specification.

*   `template <typename U> void lower(const std::vector<U>& split)`

    Reduce the dimensionality of the tensor. The number of dimensions in the tensor becomes the size of `split` plus one. The values in `split` specify the boundaries between the new dimensions. For example, `split = {1,3,4}` on a 6-dimensional tensor will yield a four-dimensional tensor, with the mapping dimension mapping `0 -> {0}, 1 -> {1,2}, 2 -> {3}, 3 -> {4,5}`.

*   `template <typename U> tensor_view<T> lowered(const std::vector<U>& split)`

    `template <typename U> const_tensor_view<T> lowered(const std::vector<U>& split) const`

    Returns a new const or non-const tensor view of lower dimensionality, as in `tensor::lower`.

*   `void rotate(unsigned dim, idx_type shift)`

    Perform a signed rotation along dimension dim. The new location of element `[i_0,i_1,...,i_dim,...]` will be `[i_0,i_1,...,i_dim-shift,...]`.

*   `template <typename U> void rotate(const std::vector<U>& shift)`

    Perform a signed rotation along each dimension, with the per-dimension shifts provided in the `std::vector` or initializer list `shift`. The new location of element `[i_0,i_1,...]` will be `[i_0-shift[0],i_1-shift[1],...]`.

*   `T& front()`

    `const T& front() const`

    For a one-dimensional tensor, return the first element.

*   `tensor_view<T> front(unsigned dim)`

    `const_tensor_view<T> front(unsigned dim) const`

    For an `n`-dimensional tensor, return a view referencing the first `n-1`-dimensional slice along dimension `dim`.

*   `T& back()`

    `const T& back() const`

    For a one-dimensional tensor, return the last element.

*   `tensor_view<T> back(unsigned dim)`

    `const_tensor_view<T> back(unsigned dim) const`

    For an `n`-dimensional tensor, return a view referencing the last `n-1`-dimensional slice along dimension `dim`.

*   `template <typename... Args> T& operator()(Args&&... args)`

    `template <typename... Args> const T& operator()(Args&&... args) const`

    Not yet implemented.

*   `template <typename... Args> tensor_view<T> operator()(Args&&... args)`

    `template <typename... Args> const_tensor_view<T> operator()(Args&&... args) const`

    Not yet implemented.

*   `T* data()`

    `const T* data() const`

    Return a pointer to the origin element (i.e. the element with all index values zero).

*   `idx_type length(unsigned dim) const`

    Return the length of dimension `dim`.

*   `const std::vector<idx_type>& lengths() const`

    Return the lengths of all dimensions.

*   `stride_type stride(unsigned dim) const`

    Return the stride of dimension `dim`.

*   `const std::vector<stride_type>& strides() const`

    Return the strides of all dimensions.

*   `unsigned dimension() const`

    Return the number of dimensions.

*   `void swap(tensor<T,Alloc>& other)`

    Swap this tensor with another. Everything is swapped, including data and layout. `swap` is also available as a free function accessible via ADL.

Tensor views support a very similar interface to tensor containers, except that they do not own the data that they reference. Additionally, views may be shifted and resized essentially for free, although the user must prevent views from accessing data outside the bounds of the underlying tensor data. Tensor view constructors are:

1.  `TODO`

# Examples