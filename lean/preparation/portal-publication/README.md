# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does reversible elementary second-order cellular automaton 115 have a finite initial state of least period 18?

## Original statement

    Does there exist an ordered pair $s=(b,c)$ of initial layers on the full integer line with finite union of supports such that $T^{18}(s)=s$ and $T^q(s)\ne s$ for every $q\in\mathbb{N}$ with $0<q<18$? Here $T$ is the two-layer update below and equality refers to both layers at every site.

## Source or original work

    Enrico Formenti and Supreeti Kamilya. The Curious Case of Reversible Elementary Second Order Cellular Automaton 115. EPTCS 445 (2026), 95–103. doi:10.4204/EPTCS.445.12. arXiv:2606.13159v1. Section 7 identifies the period-18 gap. Equation (1), Table 1 and §3 give the update, neighborhood convention and meaning of period.

## Definitions and assumptions

    The past layer $b$ and current layer $c$ are functions $\mathbb{Z}\to\{0,1\}$. The initial support condition is that $\{i\in\mathbb{Z}: b(i)=1\text{ or }c(i)=1\}$ is finite. In left, center, right order, Rule 115 is $r(L,C,R)=\neg C\lor (L\land\neg R)$. One simultaneous step is $T(b,c)=(c,d)$, where for every $i\in\mathbb{Z}$, $d(i)=b(i)\oplus r(c(i-1),c(i),c(i+1))$. Here $\oplus$ is addition modulo $2$.
