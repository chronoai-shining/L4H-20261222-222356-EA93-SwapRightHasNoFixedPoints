# The Swap Right sequence has no fixed points

## Original statement

Start with the positive integers in order, with positions numbered from $1$. At step $n=1,2,\ldots$, read the value $k$ in position $n+1$, then swap the values in positions $n$ and $n+k$. Let $a(n)$ be the value in position $n$ immediately after the swap. Then $a(n)\ne n$ for every positive integer $n$.

## Source or original work

Eddie Lin Rui stated and proved the absence of fixed points in the original entry.

## Definitions and assumptions

Each step acts on the arrangement left by the preceding one. In particular $k$ is read before the current swap. Only the two indicated entries are exchanged.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

The Swap Right Sequence

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A402/A402410.seq

Paper 6b2acbbea14114b4401be4d6 / 3 / root

SHA-256: 47e34175de9d3df5e2fa98ccbe770a7c7bb8a6cf28623e6df94918277bbc680e

OEIS A402410, revision twenty-one, lines 5 and 7, the swap rule and the assertion about fixed points

%N A402410 The Swap Right Sequence: start with the positive integers in order; at step n, swap the integers in positions n and n+k where k is the integer as position n+1; the resulting integer in position n is a(n).
%C A402410 Among the first 100000 terms, 53471 lie on a(n) = 2*n+1, 5284 on 2*a(n) = 3*n, and 2567 on 3*a(n) = 5*n+2.
%C A402410 a(n) != n for all n >= 1. Proof: At step n, if n is still at position n, it is swapped with the integer at position n+k; if n is not at position n, it has already been swapped to an earlier position, hence n cannot appear.
