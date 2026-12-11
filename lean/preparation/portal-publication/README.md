# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Ehrhart positivity of generalized snake order polytopes

## Original statement

    Let $n\in\mathbb Z_{\ge 0}$ and let $w=\varepsilon a_1\cdots a_n$ be any generalized snake word with $a_j\in\{L,R\}$ for $1\le j\le n$. Write $P(w)$ for its generalized snake poset and $L(w;t)\in\mathbb Q[t]$ for the Ehrhart polynomial of the order polytope $\mathcal O(P(w))$. It is the unique polynomial satisfying $L(w;t)=\#(t\mathcal O(P(w))\cap\mathbb Z^{2n+4})$ for every $t\in\mathbb Z_{\ge 0}$.
    
    Is $[t^k]L(w;t)\ge 0$ for every such $w$ and every $k\in\mathbb Z_{\ge 0}$?

## Source or original work

    Eon Lee, Andrés R. Vindas-Meléndez, and Zhi Wang. Generalized Snake Posets, Order Polytopes, and Lattice-Point Enumeration. arXiv preprint, version two, February twenty-seven, twenty twenty-six. Section Five, Conjecture Five dot Two, page twenty-nine.

## Definitions and assumptions

    Construct $P(w)$ on $\{0,\ldots,2n+3\}$. Begin with the covers $1\prec 0$, $2\prec 0$, $3\prec 1$, and $3\prec 2$. At step $j$ for $1\le j\le n$, add elements $2j+2$ and $2j+3$ and the covers $2j+3\prec 2j+1$, $2j+3\prec 2j+2$, and $2j+2\prec u_j$. Set $u_j=2j-1$ if $j=1$ and $a_1=L$, or if $j\ge 2$ and $a_{j-1}\ne a_j$. Set $u_j=2j$ in all other cases. These covers generate the partial order. The order polytope $\mathcal O(P(w))$ consists of the points in $[0,1]^{2n+4}$ satisfying $x_a\le x_b$ whenever $a\prec b$ is a cover.
