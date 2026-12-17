# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Eventual fixed offset of two, three or four in the Erdős–Trotter antichain threshold

## Original statement

    Do there exist a fixed $C\in\{2,3,4\}$ and an integer $R\ge 4$ such that $n_0(r)=2r+C$ for every integer $r\ge R$?

## Source or original work

    Erdős Problems discussion #776, Quanyu Tang, 17 April 2026, post 5560.

## Definitions and assumptions

    Let $n$ and $r$ be positive integers with $r\ge 2$. A family $\mathcal F\subseteq 2^{[n]}$, where $[n]=\{1,\ldots,n\}$, is admissible if $A\not\subseteq B$ for all distinct $A,B\in\mathcal F$ and for each size $t$ that occurs in $\mathcal F$, at least $r$ distinct members have cardinality $t$.
    
    Let $g(n,r)$ be the maximum number of distinct cardinalities attained by an admissible family. Let $n_0(r)$ be the least nonnegative integer $N$ such that $g(n,r)=n-3$ for every integer $n>N$.
