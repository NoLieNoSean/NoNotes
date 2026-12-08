---
id: "628"
date: 2026-12-04
time: 15:41
tags:
  - GANA1
  - assn
---

> [!Exercise] 
> Let $\sum_{i=1}^{n}\frac{1}{p_{i}}=\frac{1}{p}\leq  1$ and suppose $\phi_{i}\in L_{p_{i}}(X) \, \forall i$.
> Then prove that
> $$
> \left\lVert  \prod_{i=1}^{n}{\phi_{i}}  \right\rVert_{p} \leq \prod_{i=1}^{n}\left(\lVert \phi_{i} \rVert _{p_{i}} \right).
> $$
> 

^4ca23a

We first prove the case $p=1$ by induction on $n$. Suppose $\sum_{i=1}^{n}\frac{1}{p_{i}}=1$ with $1\leqslant q_{i}< \infty$ and $\phi_{i}\in L^{p_{i}}(X)$. 

The case $n=1$ is trivial, and $n=2$ is Holder's inequality. So, suppose $n\geqslant 3$ and that the inequality holds for $n-1$ functions. Since $p_{n}> 1$, let $p_{n}'=\frac{p_{n}}{p_{n}-1}$ be its Holder conjugate, with $1=\frac{1}{p_{n}}+\frac{1}{p'_{n}}$ and $\frac{1}{p'_{n}}=\sum_{i=1}^{n-1}\frac{1}{p_{i}}$. Let $p_{i}'=\frac{p_{i}}{p_{n}'}$, so that $\sum_{i=1}^{n-1}\frac{1}{p_{i}'}=1$, and $|\phi_{i}|^{p_{n}'}\in L^{p_{i}'}(X)$. Using the inductive hypothesis, 
$$
\begin{align}
\left\lVert \prod_{i=1}^{n} \phi_{i} \right\rVert_{1}  & \leqslant  \left\lVert \prod_{i=1}^{n-1} \phi_{i} \right\rVert _{p_{n}'}\left\lVert \phi_{n} \right\rVert _{p_{n}} \\
 & = \left\lVert \prod_{i=1}^{n-1} |\phi_{i}|^{p_{n}'} \right\rVert _{1}^{1/p_{n}'}\left\lVert \phi_{n} \right\rVert _{p_{n}} \\
 & \leqslant \left( \prod_{i=1}^{n-1}  \left\lVert |\phi_{i}|^{p_{n}'} \right\rVert _{p_{i}'} \right)^{1/p_{n}'}\left\lVert \phi_{n} \right\rVert _{p_{n}} \\
 &  = \prod_{i=1}^{n} \left\lVert \phi_{i} \right\rVert _{p_{i}}.
\end{align}
$$
Thus, the inequality is true for all $n\in \mathbb{N}$ when $p=1$. 

For general $1\leqslant p< \infty$, we scale the $p_{i}$'s by $1/p$, so that $\sum_{i=1}^{n}\frac{1}{p_{i}'}=1$, and apply the $p=1$ result:
$$
\begin{align}
\left\lVert \prod_{i=1}^{n} \phi_{i} \right\rVert _{p}^{p} & =\int \prod_{i=1}^{n} |\phi_{i}|^{p}=\left\lVert \prod_{i=1}^{n} |\phi_{i}|^{p} \right\rVert _{1}\leqslant  \prod_{i=1}^{n} \left\lVert |\phi_{i}|^{p} \right\rVert _{p_{i}'}=\prod_{i=1}^{n} \left\lVert \phi_{i} \right\rVert _{p_{i}}^{p}.
\end{align}
$$
Taking the $p$-th root on both sides, we get
$$
\begin{align}
\left\lVert \prod_{i=1}^{n} \phi_{i} \right\rVert _{p}=\prod_{i=1}^{n} \left\lVert \phi_{i} \right\rVert _{p_{i}}.
\end{align}
$$

> [!Exercise]
> Let $1\leq p <  q$, $\phi \in L_{p} \cap L_{q}$, Then prove that $\phi \in L_{r} \, \forall r \in (p, q)$. Moreover
> $$
> \begin{align}
> \lVert \phi \rVert _{r} \leqslant  \left(\lVert \phi \rVert _{p}\right)^{\alpha} \cdot \left( \lVert \phi \rVert _{q}\right)^{1-\alpha }
> \end{align}
> $$
> where $\alpha \in [0,1]$  is such that $\frac{1}{r}=\frac{\alpha}{p}+\frac{{1-\alpha}}{q}$.

Define the exponents $p_{1}=p/\alpha$ and $p_{2}=q/(1-\alpha)$; we have
$$
\frac{1}{p_{1}}+\frac{1}{p_{2}}=\frac{1}{r}.
$$
Write $|\phi|=|\phi|^{\alpha}|\phi_{1}|^{1-\alpha}$. 

$|\phi|^{\alpha}\in L^{p_{1}}$, since $|\phi|^{\alpha p_{1}}=|\phi|^{p}$. Similarly, $|\phi|^{1-\alpha}\in L^{p_{2}}$ since $|\phi|^{(1-\alpha)p_{2}}=|\phi|^{q}$. Applying [[#^4ca23a]], we get
$$
\begin{align}
\left\lVert \phi \right\rVert _{r} & =\left\lVert |\phi|^{\alpha}|\phi|^{1-\alpha} \right\rVert _{r} \\
 & \leqslant \left\lVert |\phi|^{\alpha} \right\rVert _{p_{1}}\left\lVert |\phi|^{1-\alpha} \right\rVert _{p_{2}} \\
 &  =\left\lVert \phi \right\rVert _{p}^{\alpha}\left\lVert \phi \right\rVert _{q}^{1-\alpha}.
\end{align}
$$

> [!Exercise]
> Let $H=L^{2}[0, \infty)$. For $t> 0$, show that
> $$
> (S_{t}f)(s)=\begin{cases}
> f(s-t) & s\geqslant  t \\
> 0 & s< t
> \end{cases}
> $$
> is an isometry, but not unitary (compute $S_t^*$). 

Define $T_{t}:H\to H$ by
$$
(T_{t}f)(s)= f(s+t).
$$
Now, 
$$
\begin{align}
\left\langle S_{t}f, g \right\rangle =\int_{t}^{\infty}f(s-t)\overline{g(s)} \, ds =\int_{0}^{\infty} f(s) \overline{g(s+t)} \, ds=\left\langle f, T_{t}g \right\rangle  .
\end{align}
$$
By the uniqueness of the adjoint, $S_{t}^{*}=T_{t}$. Clearly, $S^{*}_{t}S_{t}=\mathrm{id}_{H}$, but $S_{t}S^{*}_{t}\ne \mathrm{id}_{H}$. 


> [!Exercise]
> Let $I=[0, 1]$. Let $k\in L^{2}(I^{2};\mathbb{C})$. Define $T_{k}:L^{2}(I; \mathbb{C})\to L^{2}(I; \mathbb{C})$ by
> $$
> (T_{k}f)(y)=\int_{0}^{1} f(x)k(x, y) \, dx .
> $$
> Prove that $T_{k}$ is bounded. Compute $T_{k}^{*}$. 

**$T_{k}f\in L^{2}(I;\mathbb{C})$.**

Recall that $k\in L^{2}(I^{2})$ implies $\int_{I^{2}} |k|^{2}< \infty$. By [[LEC GANA1 8#^18d8a9|Fubini]], the section $x \mapsto |k(x, y)|^{2}$ is integrable (i.e., $k(\_, y)\in L^{2}(I)$) for almost all $y\in I$. Therefore, $f(x)k(x, y)$ is integrable over $x$ for fixed $y$, so $T_{k}f$ is well-defined as a map $I\to \mathbb{C}$. 

Next, we show that $T_{k}f$ is measurable. Define $F(x, y)=f(x)k(x, y)$. By [[LEC GANA1 8#^665d25]],
$$
\int_{I^{2}}|f(x)|^{2}\,d(x, y)=\int_{I}|f|^{2}\,dx,
$$
so $|f|\in L^{2}(I^{2})$.
$$
\begin{aligned} 
 \int_{I^2}|F(x,y)|\,d(x,y) &=\int_{I^2}|f(x)||k(x,y)|\,d(x,y)\\ 
  &\leqslant \|f\|_2\|k\|_2\\ &<\infty,
\end{aligned}.
$$
so $F\in L^{1}(I^{2})$. 

Thus, by [[LEC GANA1 8#^ec7a42|the version of Fubini for complex valued functions]],
$$
\begin{align}
\int_{I^{2}}  F(x, y)\,d(x, y)=\int_{I}\left( \int_{I}f(x)k(x, y)\,dx \right)\,dy.
\end{align}
$$
In particular, the map $y\mapsto \int_{I}f(x)k(x, y)\,dx$ is integrable, and a fortiori measurable. 

Finally, $T_{k}f$ is square integrable:
$$
\begin{align}
\int_{0}^{1} \lvert T_{k}f (y)\rvert ^{2} \, dy & = \int_{0}^{1} \left( \int_{0}^{1} |f(x)||k(x, y)| \, dx  \right)^{2} \, dy  \\
 & \leqslant \int_{0}^{1} \left( \int_{0}^{1} |f(x)|^{2} \, dx  \right)\left( \int_{0}^{1} |k(x, y)|^{2} \, dx  \right) \, dy \\
 &  \leqslant \lVert f \rVert _{2}^{2}\int_{0}^{1} \int_{0}^{1} |k(x, y)|^{2} \, dx  \, dy \\
 &   =\lVert f \rVert _{2}^{2}\lVert k \rVert _{2}^{2}.
\end{align}
$$

**Computing $T_{k}^{*}$** 

Consider $S:L^{2}[0, 1]\to L^{2}[0, 1]$ defined by
$$
\begin{align}
S(g)(y)=\int_{0}^{1} g(x) \overline{k(y, x)} \, dx .
\end{align}
$$
Then, 
$$
\begin{align}
\langle T_{k}f, g \rangle  & = \int_{0}^{1} \int_{0}^{1} f(x) \overline{g(y)}k(x, y) \, dx  \, dy  \\
\end{align}
$$
Define $h(x, y)=f(x) \overline{g(y)}$. By [[LEC GANA1 8#^541a16]] applied to $|f|, |g|$, we have $h\in L^{2}(I^{2})$. Since $k\in L^{2}(I^{2})$, we have $hk\in L^{1}(I^{2})$. Therefore, 
$$
\begin{align}
\int_{I^{2}}|f(x)\overline{g}(y)k(x, y)|\,d(x, y) & < \infty, 
\end{align}
$$
and we can apply Fubini:
$$
\begin{align}
\langle T_{k}f, g \rangle  & = \int_{0}^{1}f(x) \left( \int_{0}^{1}  \overline{g(y)}k(x, y) \, dy \right)  \, dx   \\
 & =\int_{0}^{1}f(x) \left( \overline{\int_{0}^{1}  g(y) \overline{k(x, y)} \, dy} \right)  \, dx .
\end{align}
$$
Since both the factors in $I\times I$ are the same measure space, we can swap $x$ and $y$:
$$
\begin{align}
\langle T_{k}f, g \rangle  & =\int_{0}^{1}f(y) \left( \overline{\int_{0}^{1}  g(x) \overline{k(y, x)} \, dx} \right)  \, dy \\
 & =\langle f, Sg \rangle 
\end{align}
$$
That $T_{k}$ is bounded and $T_{k}^{*}=S$ now follows from [[#^5d38b5]].

> [!Exercise]
> Let $H$ be a Hilbert space. Let $T:H\to H$ be linear. Let $S:H\to H$ be such that $\langle Tx, y \rangle=\langle x, Sy \rangle$. Then, $T$ is bounded, and $T^{*}=S$. 

^5d38b5


We will use the [[LEC GANA1 13#^7f08a9]]. By [[LEC GANA1 13#^5a6f7c]], we must show that if $x_{n}\to x$ and $Tx_{n}\to y$, then $Tx=y$. For any $w\in H$, using the [[LEC ANA2 16#^181916|continuity of the inner product]], 
$$
\begin{align}
\langle Tx,  w\rangle  & =\langle x, Sw \rangle  \\
 & = \lim_{ n \to \infty } \langle x_{n}, Sw \rangle  \\
 &  =\lim_{ n \to \infty } \langle Tx_{n}, w \rangle  \\
 &   =\langle y, w \rangle .
\end{align}
$$
Thus, $Tx=y$, and $T$ is bounded. It follows from the [[LEC GANA1 15#^391a15|uniqueness]] of the adjoint that $T^{*}=S$. 

