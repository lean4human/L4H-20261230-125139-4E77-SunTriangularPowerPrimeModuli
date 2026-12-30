# Is the least modulus separating powers with triangular exponents prime beyond Sun’s threshold?

## Original statement

Fix an integer $c$ with $|c|>1$. For $k=1,2,\ldots$ put $u_k=c^{k(k-1)/2}$. For each positive integer $n$, let $D(c,n)$ be the least positive integer $m$ such that $u_1,\ldots,u_n$ are pairwise incongruent modulo $m$.

Suppose neither $c$ nor $-c$ is congruent to $3$ modulo $8$. Is $D(c,n)$ prime for every such $c$ and every integer $n>|c|+1$?

## Source or original work

Zhi-Wei Sun specified the bound in revisions twelve and thirteen of OEIS A392732. Part two on MathOverflow states it as an upper bound on the largest exceptional index.

## Definitions and assumptions

Negative bases are allowed. The first term is $1$. The magnitudes increase strictly, so a modulus larger than the absolute difference of every pair separates each given finite list. In particular $D(c,1)=1$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Zhi-Wei Sun on the least moduli separating powers with triangular exponents

https://raw.githubusercontent.com/oeis/oeisdata/faa633fea89877e0ae9f325dad0f9609bc33431e/seq/A392/A392732.seq

Paper 6b2f255fd1b735231f1fb3ba / 5 / root

SHA-256: 534d835ea522dc587fd41f6a342c104c1284175a90f8f3146689a1370e0aa655

Zhi-Wei Sun, OEIS A392732, revision thirty five, lines six and eight, part two on prime values above the stated threshold.

%C A392732 Conjecture: Let c be any integer with |c| > 1, and let D(c,n) be the least positive integer m such that the n numbers c^(k*(k-1)/2) (k = 1..n) are pairwise incongruent modulo m.
%C A392732 (i) We have lim D(c,n)/n = 4 as n tends to the infinity.
%C A392732 (ii) If neither c nor -c is congruent to 3 modulo 8, then D(c,n) is prime for every integer n > |c| + 1.
