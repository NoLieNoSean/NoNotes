---
id: "567"
date: 2026-09-18
time: 14:00
tags:
  - LIALG
  - Lecture
desc: abstract Jordan decomposition for semisimple Lie algebras
P1: true
---
# Abstract Jordan decomposition for semisimple Lie algebras

Recall that $\text{ad}(x)$ is a derivation for each $x$, so $\text{ad}(L)\subseteq \mathrm{Der}(L)$. In fact, $\text{ad}(L)$ is an *ideal* of $\mathrm{Der}(L)$: for any $\delta\in \mathrm{Der}(L)$ and $x\in L$, we have
$$
\begin{align}
[\delta, \text{ad}(x)](y) & =(\delta \text{ad}(x)-\text{ad}(x)\delta)(y) \\
 & =\delta[x, y]-[x, \delta(y)] \\
 & =[\delta(x), y] \\
 & =\text{ad}(\delta(x))(y) & \forall y\in L,
\end{align}
$$
so
$$
[\delta, \text{ad}(x)]=\text{ad}(\delta(x))\in \text{ad}(L).
$$

We will now show that $\text{ad}(L)$ is in fact equal to $\mathrm{Der}(L)$ if $L$ is semisimple. 

> [!Theorem] @humphreysIntroductionLieAlgebras1972, Thm. 5.3
> If $L$ is semisimple, then $\text{ad}(L)=\mathrm{Der}(L)$ (i.e., every derivation of $L$ is inner).

^e32576

[[#^e32576]] is a consequence of the nondegeneracy of the killing form ([[LEC LIALG 7#^e8795e]]). 

We will need the following general fact, which says that the semisimple and nilpotent parts of a derivation are also derivations:

> [!Lemma]
> Let $\mathfrak{A}$ be an $F$-algebra. Let $\delta\in \mathrm{Der}(\mathfrak{A})\subseteq \mathfrak{gl}(\mathfrak{A})=\text{End}(\mathfrak{A})$. Let $\delta=\delta_{s}+\delta_{n}$ be the J-C decomposition of $\delta$ in $\text{End}(\mathfrak{A})$. Then we have $\delta_{s}, \delta_{n}\in \mathrm{Der}(\mathfrak{A})$. 
> 
> > [!Proof]-
> > 
> > Show that $\mathfrak{A}_{a}\mathfrak{A}_{b}\subseteq \mathfrak{A}_{a+b}$. 
> 

^eea5fe

> [!Definition] Abstract Jordan decomposition for semisimple Lie algebras
> 
> [[#^e32576]] can now be used to introduce an abstract Jordan decomposition in an arbitrary *semisimple* Lie algebra $L$. Since $\mathrm{Der}(L)$ coincides with $\text{ad}(L)$, $\mathrm{Der}(L)$ contains the semisimple and nilpotent parts of its elements by [[#^eea5fe]], and $L\to \text{ad}(L)$ is an isomorphism, each $x\in L$ determines *unique* elements $s, n\in L$ such that $\text{ad}(x)=\text{ad}(s)+\text{ad}(n)$, where $\text{ad}(s)$ is semisimple and $\text{ad}(n)$ is nilpotent. This means that $x=s+n$, with $[sn]=0$ (since $\text{ad}(s)$ and $\text{ad}(n)$ commute), $s$ ad-semisimple, and $n$ ad-nilpotent. We write $s=x_{s}$, $n=x_{n}$, and call these the **semisimple** and **nilpotent parts** of $x$. 
> 
> In particular, we call $x\in L$ **semisimple** if $x$ is ad-semisimple, and **nilpotent** if $x$ is ad-nilpotent. 

^ea6750

