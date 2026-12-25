# Five new lower bounds for DNA codes with constant GC-content

A4^GC(n,d,w) is the largest set of words of length n over {A,C,G,T} such that every word has exactly w letters
in {C,G} and any two words differ in at least d positions (Hamming distance). Here w = floor(n/2).

| (n, d, w) | previous best value | how it was obtained | new |
|---|---|---|---|
| (27, 18, 13) | 112 | best-known table, Aboluion 2011 Table 10.70 (Montemanni–Smith search) | **116** |
| (28, 18, 14) | 186 | same table | **200** |
| (29, 18, 14) | 310 | same table | **355** |
| (30, 18, 15) | 632 | linear code, Aboluion 2011 Table 10.65 | **650** |
| (30, 19, 15) | 254 | best-known table, Aboluion 2011 Table 10.70 | **278** |

Sources: N. Aboluion, *The construction of DNA codes using a computer algebra system*, PhD thesis, University of
Glamorgan, 2011 (Tables 10.65, 10.66, 10.69, 10.70, which include results of R. Montemanni and D. H. Smith, and of
R. Montemanni, D. H. Smith and N. Koul, "Three metaheuristics for the construction of constant GC-content DNA codes",
2014); idkyet312/dna-gc-code-bounds (December 2026). The table values are maxima over w. We also applied the standard
derivations to every published value: A(n,d) >= A(n,d+1), A(n+1,d) >= A(n,d) (append a fixed letter), and
A(n-1,d-1) >= A(n,d)/2 (delete a position, keep one GC class). None gives more than the column above.
If you know of a larger code for any of these parameters, please open an issue.

## Files and verification
`codes/GC_n<n>_d<d>_w<w>_M<size>.txt`: one codeword per line.

    python3 check.py codes/GC_n29_d18_w14_M355.txt 29 18

`check.py` checks length, alphabet, GC-content, distinct words and every pairwise distance (look at `minHam`; it also
prints a reverse-complement figure, which does not apply to these codes).

## How they were found
`grow.c`, run with group argument -1 (no symmetry): iterated greedy growth by local search, about one minute per cell.

    gcc -O3 -o grow grow.c && ./grow 29 18 -1 3000 60 55 7

Author: Cyrus White (whiteshade15). Found and checked with the help of Claude (Anthropic), an AI assistant.
