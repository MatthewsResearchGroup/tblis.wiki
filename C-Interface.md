# What TBLIS Can Do

**TBLIS** computes operations on *tensors* (and as specific cases, matrices and vectors). A tensor is essentially a multidimensional array. Each tensor has a name and a list of *indices*, each of which has a specific length. For examle, consider a multidimensional array in C:

```C
double A[10][4][5][12];
```

In tensor notation, this is denoted:

![](https://latex.codecogs.com/gif.latex?A_%7Bpqrs%7D%20%5Cin%20%5Cmathbb%7BR%7D%5E%7B10%20%5Cotimes%204%20%5Cotimes%205%20%5Cotimes%2012%7D%3D%5Cmathbb%7BR%7D%5E%7Bn_p%20%5Cotimes%20n_q%20%5Cotimes%20n_r%20%5Cotimes%20n_s%7D)

where *n<sub>x</sub>* is the length of index *x*. The indices *pqrs* are arbitrary, but are useful when defining tensor operations. The simplest tensor operations take one tensor as input and/or output. For example, the operation:

![](https://latex.codecogs.com/gif.latex?A_%7Bpqrs%7D%20%3A%3D%20%5Calpha%20B_%7Bspqr%7D)

takes each element of *B*, scales it by ![](https://latex.codecogs.com/gif.latex?%5Calpha), and writes it to a different element of *A* (the element written to is different because the indices are *transposed*, i.e. *permuted*).
