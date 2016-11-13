# What TBLIS Can Do

**TBLIS** computes operations on *tensors* (and as specific cases, matrices and vectors). A tensor is essentially a multidimensional array. Each tensor has a name and a list of *indices*, each of which has a specific length. For examle, consider a multidimensional array in C:

```C
double A[10][4][5][12];
```

In tensor notation, this is denoted:

![](https://latex.codecogs.com/gif.latex?A_%7Bpqrs%7D%20%5Cin%20%5Cmathbb%7BR%7D%5E%7Bn_p%20%5Cotimes%20n_q%20%5Cotimes%20n_r%20%5Cotimes%20n_s%7D)