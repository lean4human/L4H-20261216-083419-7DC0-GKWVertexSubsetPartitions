# A uniform partition estimate on arbitrary vertex subsets

## Original statement

Every vertex subset $A$ admits at most $\exp((|A|/2)(\log d-1+\gamma)+Cnd^{-1/3})$ partitions into singletons, edges and squares, uniformly for some absolute $C>0$ and all large $d$.

## Source or original work

Guo, Kuang and Wang give the proof in the cited edition.

## Definitions and assumptions

A subcube of the binary cube fixes some coordinates. Its dimension counts the free coordinates. Put $n=2^{d-1}$. Write $f_D(d)$ for the number of partitions with dimensions in $D$, a single index for one allowed dimension and no index for unrestricted dimensions. $p=\sqrt3-1$, $\alpha=(1-p)/2$, $\gamma=-\log p-\alpha$, $a=n(\log d-1+\gamma)$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On some problems of subcube partitions

https://arxiv.org/pdf/2612.06977v1

File SHA-256: 7910b2d62731cc1805027b4c153c29045c5f75af0f08e5a6210fd5f400b5b1cb

p. 10, Proposition 3.3

Proposition 3.3 . For every subset A\subseteq V(Q_{d}) with m=|A|/2 , Z_{d}(A)\leq\exp\left(m(\log d-1+\gamma)+O(nd^{-1/3})\right), (3.9) where the error term is uniform over all choices of A .
