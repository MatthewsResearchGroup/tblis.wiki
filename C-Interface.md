# C API

The **TBLIS** C interface packages the tensor (or matrix, vector, or scalar) specification into an object:

```C
typedef struct
{
    type_t type;
    /* implementation-defined */ scalar;
} tblis_scalar;

typedef struct
{
    type_t type;
    int conj;
    /* implementation-defined */ scalar;
    void* data;
    len_type n;
    stride_type inc;
} tblis_vector;

typedef struct
{
    type_t type;
    int conj;
    /* implementation-defined */ scalar;
    void* data;
    len_type m, n;
    stride_type rs, cs;
} tblis_matrix;

typedef struct
{
    type_t type;
    int conj;
    /* implementation-defined */ scalar;
    void* data;
    int ndim;
    len_type* len;
    stride_type* stride;
} tblis_tensor;
```

The `scalar` field holds a scalar value of any real or complex single- or double-precision number, and denotes the scalar parameter ![](https://latex.codecogs.com/gif.latex?%5Calpha) or ![](https://latex.codecogs.com/gif.latex?%5Cbeta), or the actual contents of a scalar object. The `type` parameter may have one of the following values, specifying the actual type of `*(void*)scalar` and `data[i]`: `TYPE_SINGLE = TYPE_FLOAT`, `TYPE_DOUBLE`, `TYPE_SCOMPLEX`, or `TYPE_DCOMPLEX`. The `conj` field is non-zero if the operand is to be conjugated during the operation or zero otherwise.

The tensor data and structure are specified by the `data`, `ndim`, `len`, and `stride` fields. `data` is a pointer to the origin element of the tensor (i.e. the element with all index values zero). The `ndim` parameter gives the number of dimensions (i.e. the number of indices), which is also the length of the `len` and `stride` arrays. The `len` array gives the length for each index in order. Finally, the `stride` array gives the layout of the tensor in memory. In general, `stride[k]` is the number of positions (in units of the data type) in memory between entries with consecutive values in index `k`. Usually, either the first (or the last) index has a stride of 1, and successive (preceding) indices have strides which are the product of the lengths of all preceding (successive) indices. For example a tensor with `len = {10,2,6,32}` would usually have either `stride = {1,10,20,120}` or `stride = {384,192,32,1}`. The first method is called generalized column-major order and the second is generalized row-major order. However, the strides may also be any arbitrary values such that each element of the tensor has a distinct location.

For matrices and vectors the parameters are essentially the same with the specializations `ndim = 1`, `n = len[0]`, and `inc = stride[0]` for a vector and `ndim = 2`, `m = len[0]`, `n = len[1]`, `rs = stride[0]`, and `cs = stride[1]` for a matrix.

The six basic [tensor operations](Tensor Operations) (and their matrix and vector counterparts) are accessible via:

<table>
<tr><th>Operation</th><th>Interface</th></tr>
<tr><td>add</td><td><pre lang="C">
void tblis_vector_add(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_vector* A, tblis_vector* B);

void tblis_matrix_add(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_matrix* A, tblis_matrix* B);

void tblis_tensor_add(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_tensor* A, const label_type* idx_A,
                            tblis_tensor* B, const label_type* idx_B);</pre></td></tr>

<tr><td>dot</td><td><pre lang="C">
void tblis_vector_dot(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_vector* A, const tblis_vector* B,
                      tblis_scalar* result);

void tblis_matrix_dot(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_matrix* A, const tblis_matrix* B,
                      tblis_scalar* result);

void tblis_tensor_dot(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_tensor* A, const label_type* idx_A,
                      const tblis_tensor* B, const label_type* idx_B,
                      tblis_scalar* result);</pre></td></tr>

<tr><td>reduce</td><td><pre lang="C">
void tblis_vector_reduce(const tblis_comm* comm, const tblis_config* cfg,
                         reduce_t op, const tblis_vector* A,
                         tblis_scalar* result, len_type* idx);

void tblis_matrix_reduce(const tblis_comm* comm, const tblis_config* cfg,
                         reduce_t op, const tblis_matrix* A,
                         tblis_scalar* result, len_type* idx);

void tblis_tensor_reduce(const tblis_comm* comm, const tblis_config* cfg,
                         reduce_t op,
                         const tblis_tensor* A, const label_type* idx_A,
                         tblis_scalar* result, len_type* idx);</pre></td></tr>

<tr><td>scale</td><td><pre lang="C">
void tblis_vector_scale(const tblis_comm* comm, const tblis_config* cfg,
                        tblis_vector* A);

void tblis_matrix_scale(const tblis_comm* comm, const tblis_config* cfg,
                        tblis_matrix* A);

void tblis_tensor_scale(const tblis_comm* comm, const tblis_config* cfg,
                        tblis_tensor* A, const label_type* idx_A);</pre></td></tr>

<tr><td>set</td><td><pre lang="C">
void tblis_vector_set(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_scalar* alpha, tblis_vector* A);

void tblis_matrix_set(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_scalar* alpha, tblis_matrix* A);

void tblis_tensor_set(const tblis_comm* comm, const tblis_config* cfg,
                      const tblis_scalar* alpha,
                      tblis_tensor* B, const label_type* idx_B);</pre></td></tr>

<tr><td>mult</td><td><pre lang="C">
void tblis_matrix_mult(const tblis_comm* comm, const tblis_config* cfg,
                       const tblis_matrix* A,
                       const tblis_matrix* B,
                             tblis_matrix* C);

void tblis_tensor_mult(const tblis_comm* comm, const tblis_config* cfg,
                       const tblis_tensor* A, const label_type* idx_A,
                       const tblis_tensor* B, const label_type* idx_B,
                             tblis_tensor* C, const label_type* idx_C);</pre></td></tr>
</table>