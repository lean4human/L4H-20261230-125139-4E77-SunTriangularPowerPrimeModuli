# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the least modulus separating powers with triangular exponents prime beyond Sun’s threshold?

## Original statement

    Fix an integer $c$ with $|c|>1$. For $k=1,2,\ldots$ put $u_k=c^{k(k-1)/2}$. For each positive integer $n$, let $D(c,n)$ be the least positive integer $m$ such that $u_1,\ldots,u_n$ are pairwise incongruent modulo $m$.
    
    Suppose neither $c$ nor $-c$ is congruent to $3$ modulo $8$. Is $D(c,n)$ prime for every such $c$ and every integer $n>|c|+1$?

## Source or original work

    Zhi-Wei Sun specified the bound in revisions twelve and thirteen of OEIS A392732. Part two on MathOverflow states it as an upper bound on the largest exceptional index.

## Definitions and assumptions

    Negative bases are allowed. The first term is $1$. The magnitudes increase strictly, so a modulus larger than the absolute difference of every pair separates each given finite list. In particular $D(c,1)=1$.
