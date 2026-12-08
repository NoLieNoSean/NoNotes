---
id: "631"
date: 2026-12-08
time: 10:36
tags:
---
Notation from [@hallLieGroupsLie2003]
# Real matrix groups

| Group               | Definition                                                                                                                                                                                                                         | Notes      |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| $GL(n, \mathbb{R})$ | $\det A\ne 0$                                                                                                                                                                                                                      |            |
| $SL(n, \mathbb{R})$ | $\det A=1$                                                                                                                                                                                                                         |            |
| $O(n)$              | $A^{T}A=I$                                                                                                                                                                                                                         |            |
| $SO(n)$             | $A^{T}A=I$, $\det A=1$                                                                                                                                                                                                             |            |
| $O(n, k)$           | $A^{T}gA=g$, where $g=\begin{pmatrix}I_{n} & 0 \\  0 & -I_{k}\end{pmatrix}$ is the matrix associated with the symmetric bilinear form $[x, y]_{n, k}=\sum_{i=1}^{n}x_{i}y_{i}-\sum_{i=n+1}^{n+k}x_{i}y_{i}$ on $\mathbb{R}^{n+k}$. |            |
| $SO(n, k)$          | $A\in O(n, k)$ with $\det A =1$.                                                                                                                                                                                                   |            |
| $Sp(n, \mathbb{R})$ | $A^{T}JA=J$, where $J=\begin{pmatrix}0 & I_{n} \\  -I_{n} & 0 \end{pmatrix}$ is the matrix associated with the skew-symmetric bilinear form $B[x, y]=\sum_{i=1}^{n}x_{i}y_{n+i}-x_{n+i}y_{i}$ on $\mathbb{R}^{2n}$.                | $\det A=1$ |

# Complex matrix groups

| Group               | Definition                                                                                                                                                                                                          | Notes      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| $GL(n, \mathbb{C})$ | $\det A\ne 0$                                                                                                                                                                                                       |            |
| $SL(n, \mathbb{C})$ | $\det A=1$                                                                                                                                                                                                          |            |
| $U(n)$              | $A^{*}A=I$                                                                                                                                                                                                          |            |
| $SU(n)$             | $A^{*}A=I$, $\det A=1$                                                                                                                                                                                              |            |
| $O(n, \mathbb{C})$  | $A^{T}A=I$                                                                                                                                                                                                          |            |
| $SO(n, \mathbb{C})$ | $A^{T}A=I$, $\det A=1$                                                                                                                                                                                              |            |
| $Sp(n, \mathbb{C})$ | $A^{T}JA=J$, where $J=\begin{pmatrix}0 & I_{n} \\  -I_{n} & 0 \end{pmatrix}$ is the matrix associated with the skew-symmetric bilinear form $B[x, y]=\sum_{i=1}^{n}x_{i}y_{n+i}-x_{n+i}y_{i}$ on $\mathbb{C}^{2n}$. | $\det A=1$ |
| $Sp(n)$             | $Sp(n, \mathbb{C})\cap U(2n)$                                                                                                                                                                                       |            |

Misc remarks
1. $SU(2)$ is homeomorphic to $S^{3}\subseteq \mathbb{R}^{4}$. 
2. $SO(2)$ is homeomorphic to $S^{1}\subseteq \mathbb{R}^{2}$. 
3. $SO(3)$ is homeomorphic to $\mathbb{R}\mathbb{P}^{3}$. 
4. $Sp(1, \mathbb{R})=SL(2, \mathbb{R})$, $Sp(1, \mathbb{C})=SL(2, \mathbb{C})$, and $Sp(1)=SU(2)$. 