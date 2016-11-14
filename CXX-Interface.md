# Overwiew

The **TBLIS** [C interface](C Interface) is complicated by requiring explicit user specification and management of tensor layouts, generic typing, etc. The C++ interface is designed to streamline this process by providing convenient tensor, matrix, and vector *container* and *view* objects. **TBLIS** containers behave similarly to STL containers in that they own the tensor/matrix/vector data and handle allocation and deallocation based on the container lifetime. Views offer a similar interface for accessing the underlying data, but do not imply ownership and are relatively lightweight. View come in two flavors: `const_view`s that do not allow modification of the underlying data (but can be shifted, resized, etc.), and non-const `view`s, that do allow modification. Container and view objects are templated over the underlying data type.

### Tensor, Matrix, and Vector Objects

| Object Type | Tensor | Matrix | Vector |
| ----------- | ------ | ------ | ------ |
| container   | tensor<T> | matrix<T> | row<T> |
| const view | const_tensor_view<T> | const_matrix_view<T> | const_row_view<T> |
| non-const view | tensor_view<T> | matrix_view<T> | row_view<T> |