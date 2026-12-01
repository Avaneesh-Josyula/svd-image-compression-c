# Image Compression with Truncated SVD in C

Low-rank image compression written from scratch in C. The program loads an image as a greyscale
matrix *A*, computes its top *k* singular values and vectors, rebuilds the rank-*k* approximation
*A<sub>k</sub> = U<sub>k</sub> Σ<sub>k</sub> V<sub>k</sub><sup>T</sup>* and reports the error
‖A − A<sub>k</sub>‖<sub>F</sub>. No linear algebra library is used: matrix products, norms, power
iteration and deflation are all written by hand. Image reading and writing uses the single-header
[stb](https://github.com/nothings/stb) libraries.

*Software assignment for EE1030, IIT Hyderabad. Individual work by Josyula G S Avaneesh (EE25BTECH11030).*

## Method

The report ([report.pdf](report.pdf)) compares four ways to compute an SVD:

| Method | Verdict |
|---|---|
| Golub–Kahan–Reinsch | Standard and accurate, but very complex to write from scratch |
| One-sided Jacobi | Simpler (2×2 rotations), but computes the full SVD |
| **Power iteration with deflation** | **Implemented.** Only the top *k* singular triplets are needed, and each step is simple |
| Subspace (orthogonal) iteration | More stable, but needs a QR decomposition |

For each of the *k* components: run power iteration on *AᵀA* (25 iterations) to get the dominant
right singular vector *v* and eigenvalue λ, set σ = √λ and *u* = *Av* / σ, then deflate
*AᵀA ← AᵀA − λvvᵀ* and repeat.

## Results

| Image | k = 5 | k = 20 | k = 50 | k = 100 |
|---|---|---|---|---|
| greyscale.png (1024×1024) | 11146.3 | 3809.7 | 1504.1 | 981.2 |
| globe.jpg (840×879) | 20704.3 | 10636.6 | 6211.1 | 3719.2 |
| einstein.jpg (186×182) | 4714.1 | 2127.1 | 885.0 | 199.2 |

*Frobenius norm of the error ‖A − A<sub>k</sub>‖<sub>F</sub>, pixel values 0–255.*

<p>
  <img src="figs/globe/globe.jpg" width="24%" alt="Original globe image">
  <img src="figs/globe/globe5.jpg" width="24%" alt="Globe at rank 5">
  <img src="figs/globe/globe20.jpg" width="24%" alt="Globe at rank 20">
  <img src="figs/globe/globe100.jpg" width="24%" alt="Globe at rank 100">
</p>

*Original, then k = 5, 20 and 100.*

## Build and run

```bash
gcc -O2 codes/c_main/SVD.c -o svd -lm
./svd
```

The program asks for the file type (`jpg` or `png`), the input file, the output file and the rank *k*:

```
Enter type of file (jpg/png): jpg
Enter input filename: figs/einstein/einstein.jpg
Enter output filename: einstein_k20.jpg
Enter rank (k): 20
```

Power iteration starts from a random vector, so the error changes slightly from run to run.

## Layout

```
codes/c_main/SVD.c   the whole implementation
codes/c_libs/        stb_image.h, stb_image_write.h (third-party, public domain / MIT)
figs/                input images and their rank-5/20/50/100 reconstructions
tables/              results table used in the report
report.tex, *.sty    report source (LaTeX); report.pdf is the compiled report
```
