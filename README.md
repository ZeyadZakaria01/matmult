# Matrix Multiplication with Threads

Multiplies two matrices in C in three ways and times each one, to show when threads help and when they make things slower.

| Version | Threads | Time |
|---|---|---|
| `matmult` | None (one loop after another) | 0.33 s |
| `matmult_v1` | One per element of the result (32,000) | 0.57 s |
| `matmult_v2` | One per row of the result (200) | 0.05 s |

*Median of three runs for a 200×5000 matrix times a 5000×160 matrix, on a laptop with 16 hardware threads, built without compiler optimization, as the `Makefile` does.*

One thread per row is about six times faster than no threads. One thread per element is slower than no threads, because creating 32,000 threads costs more than the work they do. With `-O2`, the plain loop and one thread per row get faster, so one thread per element looks even worse.

## Run it

You need Linux, `gcc` and `make`.

```bash
git clone https://github.com/ZeyadZakaria01/matmult.git
cd matmult
make
./lab6
```

The program takes no arguments. It fills two small matrices with generated numbers, then prints the inputs, the result and the time for each version. At this small size the plain loop is fastest.

To repeat the measurement above, change the sizes in `project.c` to these and run `make` again:

```c
int l = 200, m = 5000, n = 160;   // A is l x m, B is m x n, C is l x n
```

Also comment out the `printMatrices` calls, or the program prints every number.
