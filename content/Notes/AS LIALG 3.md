---
id: "629"
date: 2026-12-06
time: 07:49
tags:
  - LIALG
  - assn
draft: true
---
# Problem 1

## Part a

### $Z(\lambda)$ is an $L$-module

We get a linear map $\rho:L\to \mathfrak{gl}(Z(\lambda))$ by extending the actions of $x, y, h$ linearly. 
Since $\{ x, y, h \}$ is a basis of $L$, it suffices to check that their action respects the Lie bracket on every basis vector $v_{i}$. 

$[\rho(h), \rho(y)]=\rho[h, y]$:
$$
\begin{aligned} h \cdot (y \cdot v_i) - y \cdot (h \cdot v_i) &= (i+1)\, h \cdot v_{i+1} - (\lambda - 2i)\, y \cdot v_i \\ &= (i+1)(\lambda - 2i - 2)v_{i+1} - (\lambda - 2i)(i+1)v_{i+1} \\ &= -2(i+1)v_{i+1} = (-2y) \cdot v_i. \end{aligned}
$$

$[\rho(h), \rho(x)]=\rho[h, x]$:
$$
\begin{aligned} h \cdot (x \cdot v_i) - x \cdot (h \cdot v_i) &= (\lambda - i + 1)\, h \cdot v_{i-1} - (\lambda - 2i)\, x \cdot v_i \\ &= (\lambda - i + 1)(\lambda - 2i + 2)v_{i-1} - (\lambda - 2i)(\lambda - i + 1)v_{i-1} \\ &= 2(\lambda - i + 1)v_{i-1} = (2x) \cdot v_i. \end{aligned}
$$

$[\rho(x), \rho(y)]=\rho[x, y]$:
$$
\begin{aligned} x \cdot (y \cdot v_i) - y \cdot (x \cdot v_i) &= (i+1)\, x \cdot v_{i+1} - (\lambda - i + 1)\, y \cdot v_{i-1} \\ &= (i+1)(\lambda - i)v_i - i(\lambda - i + 1)v_i \\ &= (\lambda - 2i)v_i = h \cdot v_i. \end{aligned}
$$

Hence, $\rho$ is a Lie algebra homomorphism, making $Z(\lambda)$ and $L$-module. 

### Every nonzero $L$-submodule contains a maximal vector

Recall that a maximal vector is an $h$-eigenvector annihilated by $x$. 

Let $W\subseteq Z(\lambda)$ be a nonzero $L$-submodule. Pick any nonzero $w\in W$, and write
$$
w=\sum_{j=1}^{k} c_{j}v_{i_{j}}, \quad c_{j}\ne 0, 0\leqslant  i_{1}<\dots < i_{k}.
$$
Since $\text{char}(F)=0$, the $h$-eigenvalues $\mu_{j}=\lambda-2i_{j}$ are pairwise distinct. $W$, being an $L$-submodule, is invariant under the action of $h$. Thus, 
$$
h^{r}\cdot w=\sum_{j=1}^{k} c_{j}\mu_{j}^{r}v_{i_{j}}\in W\quad r=0,1, \dots, k-1.
$$
Let $M$ denote the Vandermonde matrix $(\mu_{j}^{r})_{0\leqslant r\leqslant k-1, 1\leqslant j\leqslant k}$. We then have the matrix equation
$$
M\begin{bmatrix}
c_{1}v_{i_{1}} \\
\vdots \\
c_{k}v_{i_{k}}
\end{bmatrix}=\begin{bmatrix}
h^{0}\cdot w \\
\vdots \\
h^{k-1}\cdot w.
\end{bmatrix}
$$
Since $M$ is invertible, we have each $c_{j}v_{i_{j}}\in W$, and hence $v_{i_{j}}\in W$. Thus the set $S=\{ n\in \mathbb{Z}_{\geqslant 0}:v_{n}\in W \}$ is nonempty. 

Let $m=\min S$. Then, $v_{m}\in W$ is a nonzero $h$-eigenvector. Since $W$ is $x$-stable, 
$$
x\cdot v_{m}=(\lambda-m+1)v_{m-1}\in W.
$$
If $m=0$, then $x\cdot v_{m}=0$ immediately as $v_{-1}=0$. If $m\geqslant 1$, minimality of $m$ forces $\lambda-m+1=0$, and hence $x\cdot v_{m}=0$. Thus, $v_{m}\in W$ is a maximal vector. 

## Part b


### $v_{i}$ is a maximal eigenvector

We have $v_{i}\ne 0$, $h\cdot v_{i}=(\lambda-2i)v_{i}=\mu v_{i}$, and $x\cdot v_{i}=(\lambda-i+1)v_{i-1}=0$. Thus, $v_{i}$ is a maximal vector of weight $\mu$. 

### the monomorphism

Denote the standard basis of $Z(\mu)$ by $\{ w_{0}, w_{1}, \dots \}$. Note that in $Z(\mu)$, $y^{k}\cdot w_{0}=k!w_{k}$, so any $L$-module homomorphism $\phi:Z(\mu)\to Z(\lambda)$ with $\phi(w_{0})=v_{i}$ must satisfy
$$\phi(w_k) = \frac{1}{k!}\, y^k \cdot v_i = \frac{(i+1)(i+2)\cdots(i+k)}{k!}\, v_{i+k} = \binom{i+k}{k} v_{i+k} \qquad (k \ge 0).$$
Define $\phi:Z(\mu)\to Z(\lambda)$ linearly using this formula. 

We have to verify that $\phi$ is an $L$-module homomorphism on every $w_{k}$.

$h$-action:
$$\phi(h \cdot w_k) = (\mu - 2k)\binom{i+k}{k} v_{i+k} = (\lambda - 2(i+k))\binom{i+k}{k} v_{i+k} = h \cdot \phi(w_k).$$
$y$-action:
$$\phi(y \cdot w_k) = (k+1)\binom{i+k+1}{k+1} v_{i+k+1} = (i+k+1)\binom{i+k}{k} v_{i+k+1} = y \cdot \phi(w_k).$$
$x$-action: For $k=0$, $\phi(x\cdot w_{0})=0=x\cdot v_{i}=x\cdot \phi(w_{0})$. For $k\geqslant 1$, using $\lambda=i-1$ and $\mu=\lambda-2i=-i-1$,
$$\phi(x \cdot w_k) = (\mu - k + 1)\binom{i+k-1}{k-1} v_{i+k-1} = -(i+k)\frac{(i+k-1)!}{i!(k-1)!}\, v_{i+k-1} = -\frac{(i+k)!}{i!(k-1)!}\, v_{i+k-1},$$
$$x \cdot \phi(w_k) = \binom{i+k}{k}(\lambda - (i+k) + 1)\, v_{i+k-1} = \frac{(i+k)!}{i!k!}(-k)\, v_{i+k-1} = -\frac{(i+k)!}{i!(k-1)!}\, v_{i+k-1}.$$

Thus $\phi$ is a well-defined $L$-module homomorphism. Since $\text{char}(F)=0$, $\binom{i+k}{k}\ne 0$ for all $k\geqslant 0$. Hence $\phi$ maps the basis $\{ w_{k} \}_{k\geqslant 0}$ to nonzero scalar multiples of the distinct basis vectors $\{ v_{i+k} \}_{k\geqslant 0}$, which are linearly independent. Therefore, $\ker \phi=0$, and $\phi$ is a homomorphism with 
$$
\mathrm{im}\,\phi=\text{span}_{F}\{ v_{k}:k\geqslant  i \}.
$$

### Irreducibility of $\mathrm{im}\,\phi$

Since $\phi$ is injective, $\mathrm{im}\,\phi\cong Z(\mu)$ with $\mu=-i-1$. Let $U\subseteq Z(\mu)$ be a nonzero $L$-submodule. By part (a), $U$ contains a basis vector $w_{m}$ ($m\geqslant 0$) such that $x\cdot w_{m}=0$. If $m\geqslant 1$, 
$$x \cdot w_m = (\mu - m + 1)w_{m-1} = -(i + m)w_{m-1} \neq 0$$
because $i\geqslant 0$ and $m\geqslant 1$ and $\text{char}(F)=0$. Therefore, $m=0$, so $w_{0}\in U$. By applying $y$, we obtain $w_{k}=\frac{1}{k!}y^{k}w_{0}\in U$ for all $k\geqslant 0$, so $U=Z(\mu)$. Thus, $Z(\mu)\cong \mathrm{im}\,\phi$ is irreducible (this does not contradict the failure of $Z(i-1)$ when $i> 0$). 

### Irreducibility of $Z(\lambda)/\mathrm{im}\,\phi$ 

Recall that $i$ is a nonnegative integer. 

When $i=0$, $\lambda=\mu=-1$, $\phi=\mathrm{id}_{Z(-1)}$, so $\mathrm{im}\,\varphi=Z(-1)$ is irreducible and $Z(-1)/\mathrm{im}\,\phi=0$. 

Suppose $i> 0$. Setting $\overline{v}_{k}=v_{k}+\mathrm{im}\,\phi$, the quotient $Q=Z(\lambda)/\mathrm{im}\,\phi$ has basis $\{ \overline{v}_{0}, \dots, \overline{v}_{i-1} \}$. Let $U\subseteq Q$ be a nonzero $L$-submodule. Because the $h$-eigenvalues $\lambda, \lambda-2, \dots, \lambda-2(i-1)$ on this basis are distinct, the same argument as in Part (a) shows that $U$ is spanned by a nonempty subset of $\{ \overline{v}_{0}, \dots, \overline{v}_{i-1} \}$. 

Let $m=\min\{ k:\overline{v}_{k}\in U \}$. Since $U$ is $x$-stable, 
$$
x\cdot \overline{v}_{m}=(\lambda-m+1)\overline{v}_{m-1}=(i-m)\overline{v}_{m-1}\in U.
$$
If $m\geqslant 1$, since $0< i-m$, we have $\overline{v}_{m-1}\in U$, contradicting the minimality of $m$. Thus, $m=0$ and $\overline{v}_{0}\in U$. As before, applying $y^{k}$ gives $\overline{v}_{k}=\frac{1}{k!}y^{k}\cdot \overline{v}_{0}\in U$ for every $0\leqslant k\leqslant i-1$, so $U=Q$. Hence $Z(\lambda)/\mathrm{im}\,\phi$ is irreducible. 

### $Z(\lambda)$ is not completely reducible when $i> 0$

Suppose for contradiction that $Z(\lambda)$ is completely reducible. Then there exists an $L$-submodule $W\subseteq Z(\lambda)$ such that $Z(\lambda)=\mathrm{im}\,\phi \oplus W$. 

Since $i> 0$, $W\cong Z(\lambda)/\mathrm{im}\,\phi$ is nonzero. By (a), $W$ contains a maximal vector $v_{m}$, $m\geqslant 0$. So, 
$$
0=x\cdot v_{m}=(i-m)v_{m-1}.
$$
This forces either $m=0$ or $m=i$:
1. If $m=i$, then $0\ne v_{i}\in \mathrm{im}\,\phi \cap W$, a contradiction. 
2. If $m=0$, then $v_{0}\in W$, whence $v_{i}=\frac{1}{i!}y^{i}\cdot v_{0}\in W$, again a contradiction. 

Hence $\mathrm{im}\,\phi$ has no $L$-submodule complement in $Z(\lambda)$, so $Z(\lambda)$ is not completely reducible when $i> 0$. 

### Irreducibility when $\lambda+1 \not\in \mathbb{Z}_{\geqslant 0}$

Let $W\subseteq Z(\lambda)$ be a nonzero $L$-submodule. By (a), $W$ contains a maximal vector $v_{m}$ for some $m\geqslant 0$. If $m> 1$, then $0=x\cdot v_{m}=(\lambda-m+1)v_{m-1}$ forces $\lambda+1=m\geqslant 0$, contradicting the hypothesis. Therefore $m=0$, so $v_{0}\in W$, whence $v_{k}=\frac{1}{k!}y^{k}\cdot v_{0}\in W$ for all $k\geqslant 0$ and $W=Z(\lambda)$, proving that $Z(\lambda)$ is irreducible. 



