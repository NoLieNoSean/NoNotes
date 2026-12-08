---
id: "627"
date: 2026-12-02
time: 08:18
tags:
  - GANA1
  - assn
---
# Problem 1

Let $\{ (x_{n}, Px_{n}) \}$ be a sequence in the graph of $P$ converging to $(x, y)\in X\times X$. By the closed graph theorem, it suffices to show that $y=Px$. 

Consider the sequence $\{ x_{n}-Px_{n} \}$. On applying $P$ element-wise, we get
$$
Px_{n}-Px_{n}=0,
$$
so $\{ x_{n}-Px_{n} \}\subseteq \ker P$. Since $\{ x_{n}-Px_{n} \}\to x-y$ and $\ker P$ is closed, $Px=Py$. Since $\text{Ran}(P)$ is closed and $Px_{n}\to y$, there exists $z$ such that $y=Pz$. Therefore, $Px=PPz=Pz=y$. 

# Problem 2

$$
\left| \frac{1}{k} \sum_{i=1}^{k}\xi_{i} \right|\leqslant  \frac{1}{k}k\lVert \{ \xi_{n} \} \rVert _{\infty}=\lVert \{ \xi_{n} \} \rVert _{\infty}\quad \quad \forall k,
$$
so $T$ is well defined as a linear operator form $\ell^{\infty}\to \ell^{\infty}$. This also shows that $T$ is bounded with norm $\leqslant 1$. Since $T$ maps the constant sequence $(1, 1, \dots)$ to itself, $\lVert T \rVert=1$. 

# Problem 3

Fix $x\in H$ and define the functional $\varphi_{x}:H\to \mathbb{C}$ by $\varphi_{x}(y)=\langle y, x \rangle_{1}$. This is bounded:
$$
| \varphi_{x}(y) |=|\langle y, x \rangle _{1}|\leqslant \lVert y \rVert _{1}\lVert x \rVert _{1}\leqslant \lVert y \rVert \lVert x \rVert.
$$
By the Riesz lemma, there exists unique $Tx\in H$ such that $\langle y, Tx \rangle=\langle y, x \rangle_{1}$. Taking the conjugate on both sides yields $\langle Tx, y \rangle=\langle x, y \rangle_{1}$ for all $x, y\in H$. 

For $\alpha\in \mathbb{C}$ and $x_{1}, x_{2}, y\in H$, 
$$
\langle T(\alpha x_{1}+x_{2}), y \rangle=\langle \alpha x_{1}+x_{2}, y \rangle _{1}=\alpha \langle x_{1}, y \rangle _{1}+\langle x_{2}, y \rangle _{1}=\alpha \langle Tx_{1}, y \rangle +\langle Tx_{2}, y \rangle ,
$$
so $T$ is linear. Moreover, 
$$
\lVert Tx \rVert ^{2}=\langle Tx, Tx \rangle =\langle x, Tx \rangle _{1}\leqslant \lVert x \rVert \lVert Tx \rVert, 
$$
so $\lVert Tx \rVert\leqslant \lVert x \rVert$ for all $x$, so $\lVert T \rVert\leqslant 1$. 

$T$ is self-adjoint:
$$
\langle Tx, y \rangle = \langle x, y \rangle_1 = \overline{\langle y, x \rangle_1} = \overline{\langle Ty, x \rangle} = \langle x, Ty \rangle \implies T^* = T.
$$

The positivity and injectivity of $T$ follow from the positive definiteness of $\langle , \rangle_{1}$:
$$
\begin{align}
 & \langle Tx, x \rangle =\langle x, x \rangle _{1}> 0 & \forall x\ne 0 \\&  \langle Tx , x\rangle =0 \implies \langle x, x \rangle _{1}=0\implies x=0  & \forall x
\end{align}
$$
$T\leqslant I$ follows from $\lVert \cdot \rVert_{1}\leqslant \lVert \cdot \rVert$:
$$
\begin{align}
\langle (I-T)x, x \rangle =\langle x, x \rangle -\langle x, x \rangle _{1}\geqslant  0.
\end{align}
$$

# Problem 4

For any $g\in L^{2}[0, 1]$, 
$$
\begin{align}
\lVert (T_{f_{n}}-T_{f})g \rVert ^{2}_{2} & =\int_{0}^{1} |f_{n}(x)-f(x)|^{2}|g(x)|^{2} \, dx  \\
 & \leqslant \lVert f_{n}-f \rVert _{\infty}^{2}\lVert g \rVert _{2^{2}}.
\end{align}
$$
Taking supremum over all $g$ with $\lVert g \rVert=1$, we get 
$$
\lVert T_{f_{n}}-T_{f} \rVert _{2}\leqslant \lVert f_{n}-f \rVert _{\infty}.
$$
Since $\{ f_{n} \}\to f$ uniformly, $\lVert T_{f_{n}}-T_{f} \rVert\to 0$. 

# Problem 5

We have $\lVert S \rVert=1$ and $S^{*}S=I$. 

$\phi$ is linear:
$$
\phi(\alpha T_1 + T_2) = S^*(\alpha T_1 + T_2)S = \alpha S^* T_1 S +  S^* T_2 S = \alpha \phi(T_1) +  \phi(T_2).
$$
$\phi$ is bounded:
$$
\lVert \phi(T) \rVert =\lVert S^{*}TS \rVert \leqslant \lVert S^{*} \rVert \lVert T \rVert \lVert S \rVert =\lVert T \rVert \implies \lVert \phi \rVert \leqslant  1.
$$
Since $\phi(I)=I$, we have $\lVert \phi \rVert=1$. 

Assuming $S$ is unitary (so that $SS^{*}=I$),
$$
S^{*}TS=0 \implies SS^{*}TSS^{*}=0\implies T=0,
$$
so $\phi$ is injective. 

# Problem 6

Define $P=(U+I)/2$. By [[LEC GANA1 15#^71faab]], it suffices to show that $P$ is idempotent and self adjoint. 
$$
P^2 = \frac{1}{4}(U + I)^2 = \frac{1}{4}(U^2 + 2U + I) = \frac{1}{4}(I + 2U + I) = \frac{1}{2}(U + I) = P.
$$
$$
P^* = \frac{1}{2}(U^* + I^*) = \frac{1}{2}(U + I) = P.
$$

# Problem 7

Fix $x\in H$. We have
$$
\begin{align}
\lVert U_{n}x=Ux \rVert ^{2} & =\lVert U_{n}x \rVert ^{2}+\lVert Ux \rVert ^{2}-2\,\text{Re}\langle U_{n}x, Ux \rangle \\
 & =2\lVert x \rVert ^{2}-2\,\text{Re}\langle U_{n}x, Ux \rangle.
\end{align}

$$
By the hypothesis, $\langle U_{n}x, Ux \rangle\to \langle Ux, Ux \rangle=\lVert Ux \rVert^{2}=\lVert x \rVert^{2}$. Thus, 
$$
\lVert U_{n}x-Ux \rVert ^{2}\to 0.
$$

# Problem 8

Case 1: $1\leqslant p< q\leqslant \infty$. 

Choose $\alpha\in \mathbb{R}$ such that $1/q<\alpha< 1/p$ (with $1/\infty=0$), and define
$$
f(x)=x^{-\alpha}1_{(0, 1)}(x).
$$
Since $\alpha p< 1$, $\int |f|^{p}=\int_{0}^{1} x^{-\alpha p} \, dx=\frac{1}{1-\alpha p}< \infty$, so $f\in L^{p}(\mathbb{R})$. 
If $q< \infty$, then $\alpha q> 1$, so $\int |f|^{q}=\int_{0}^{1} x^{-\alpha q} \, dx=\infty$, so $f\not\in L^{q}(\mathbb{R})$.
If $q=\infty$, then for every $M> 0$, $f(x)> M$ on $(0, M^{-1/\alpha})$, which has positive Lebesgue measure. Thus, $\lVert f \rVert_{\infty}=\infty$, and $f\not\in L^{\infty}(\mathbb{R})$.

Case 2: $1\leqslant q< p\leqslant \infty$.

Choose $\beta\in \mathbb{R}$ such that $1/p<\beta< 1/q$, and define
$$
f(x)=x^{-\beta}1_{(1, \infty)}(x).
$$
If $p< \infty$, then $\beta p> 1$, so $\int |g|^{p}=\int_{1}^{\infty} x^{-\beta p} \, dx=\frac{1}{\beta p-1}< \infty$, so $g\in L^{p}(\mathbb{R})$. 
If $p=\infty$, $\lVert g \rVert_{\infty}=1< \infty$, so $g\in L^{\infty}(\mathbb{R})$. 
However, since $\beta q< 1$, $\int |g|^{q}=\int_{1}^{\infty} x^{-\beta q} \, dx=\infty$, so $g\not\in L^{q}(\mathbb{R})$. 

# Problem 9

Since $|f(x)|\leqslant \lVert f(x) \rVert_{\infty}$ a.e., we have $|f|^{n+1}\leqslant \lVert f \rVert_{\infty}|f|^{n}$ a.e., and integrating on both sides gives
$$
\begin{align}
\alpha_{n+1}\leqslant \lVert f \rVert _{\infty}\alpha_{n}\implies \frac{\alpha_{n+1}}{\alpha_{n}}\leqslant  \lVert f \rVert _{\infty}\implies \limsup_{n}\frac{\alpha_{n+1}}{\alpha_{n}}\leqslant \lVert f \rVert _{\infty}.
\end{align}
$$

To obtain the lower bound, we apply Holder's inequality to $|f|^{n}\cdot 1$ with exponents $p=\frac{n+1}{n}$ and $q=n+1$:
$$
\alpha_{n}=\int |f|^{n}\cdot1\leqslant \left( \int |f|^{n+1} \right)^{\frac{n}{n+1}}\left( \int 1 \right)^{\frac{1}{n+1}}{}=\alpha_{n+1}^{\frac{n}{n+1}}\mu(\Omega)^{\frac{1}{n+1}}\implies \frac{\alpha_{n+1}}{\alpha_{n}}\geqslant  \frac{\alpha_{n+1}^{\frac{1}{n+1}}}{\mu(\Omega)^{\frac{1}{n+1}}}.
$$
Fix $\epsilon\in(0, \lVert f \rVert_{\infty})$. Let $E_{\epsilon}=\{ x\in \Omega :|f(x)|> \lVert f \rVert_{\infty}-\epsilon\}$; we have $0< \mu(E_{\epsilon})< \mu(\Omega)$. Therefore, 
$$
\begin{align}
 & \alpha_{n+1}\geqslant  \int_{E_{\epsilon}} |f|^{n+1}\geqslant  (\lVert f \rVert _{\infty}-\epsilon)^{n+1}\mu(E_{\epsilon}) . \\
\implies &  \alpha_{n+1}^{\frac{1}{n+1}}\geqslant   (\lVert f \rVert _{\infty}-\epsilon)\mu(E_{\epsilon})^{\frac{1}{n+1}}.
\end{align}
$$
Plugging this into the first inequality, we obtain
$$
\begin{align}
\frac{\alpha_{n+1}}{\alpha_{n}}\geqslant  (\lVert f \rVert _{\infty}-\epsilon) \left( \frac{\mu(E_{\epsilon})}{\mu(\Omega)} \right)^{\frac{1}{n+1}}.
\end{align}
$$
Since $\mu(E_{\epsilon})/\mu(\Omega)< 1$, $(\mu(E_{\epsilon})/\mu(\Omega))^{\frac{1}{n+1}}\to 1$ as $n\to \infty$, so we obtain
$$
\liminf_{n}\frac{\alpha_{n+1}}{\alpha_{n}}\geqslant  \lVert f \rVert _{\infty}-\epsilon.
$$
Since $\epsilon< \lVert f_{\infty} \rVert$ was arbitrary, it follows that $\liminf_{n} \alpha_{n+1}/\alpha_{n}\geqslant \lVert f_{\infty} \rVert$. 

# Problem 10

Recall that for a complex measure $\mu$, $|\mu|$ is a finite positive measure. 

Let $\mu_{1}, \mu_{2}$ be complex measures on $(X, \mathcal{F})$. For any measurable partition $\{ E_{n} \}_{n=1}^{\infty}$ of $X$, we have
$$
\begin{align}
\sum_{k=1}^{\infty} |(\mu_{1}+\mu_{2})(E_{k})|=\sum_{k=1}^{\infty} |\mu_{1}(E_{k})+\mu_{2}(E_{k})|\leqslant \sum_{k=1}^{\infty} |\mu_{1}(E_{k})|+\sum_{k=1}^{\infty} |\mu_{2}(E_{k})|\leqslant |\mu_{1}|(X) +|\mu_{2}|(X).
\end{align}
$$
Taking the supremum over all measurable partitions, we get
$$
|\mu_{1}+\mu_{2}|(X)\leqslant |\mu_{1}|(X)+|\mu_{2}|(X).
$$

The assignment $\mu \mapsto |\mu|(X)$ is clearly positive definite, since if $|\mu|(X)=0$, then $|\mu(E)|=0$ for all $E\subseteq X$. Thus, the space $M(X)$ of all complex measures on $X$ is a normed space. 

It remains to show that it is complete. Let $\{ \mu_{n} \}_{n=1}^{\infty}$ be a Cauchy sequence in $(M(X), \lVert \cdot \rVert)$. For $E\in \mathcal{F}$, 
$$
\begin{align}
|\mu_{n}(E)-\mu_{m}(E)|\leqslant |\mu_{n}-\mu_{m}|(X)=\lVert \mu_{n}-\mu_{m} \rVert \to 0 \text{ as }n, m\to \infty.
\end{align}
$$
Since $\mathbb{C}$ is complete, there exists a limit for each $E$, and we can define $\mu(E):=\lim_{ n \to \infty }\mu_{n}(E)$. Clearly, $\mu(\emptyset)=0$. 

We have to show that $\mu$ is a complex measure, i.e., $\mu$ is countably additive. Let $\{ E_{k} \}_{k=1}^{\infty}$ be pairwise disjoint sets in $\mathcal{F}$ with $E=\coprod_{k=1}^{\infty}E_{k}$. Given $\epsilon> 0$, choose $N\in \mathbb{N}$ such that $\lVert \mu_{n}-\mu_{m} \rVert<\epsilon$ for all $n, m> N$. For any $M\in \mathbb{N}$ and $n\geqslant N$, 
$$
\sum_{k=1}^{M} |\mu_{n}(E_{k})-\mu_{N}(E_{k})|\leqslant |\mu_{n}-\mu_{N}|(X)<\epsilon.
$$
Letting $n\to \infty$ and $M\to \infty$ yields
$$
\sum_{k=1}^{\infty} |\mu_{}(E_{k})-\mu_{N}(E_{k})|\leqslant  \epsilon.
$$
Using the countable additivity of $\mu_{N}$, 
$$
\begin{align}
\left\vert{}\mu(E) - \sum_{k=1}^\infty \mu(E_k)\right\vert{}  & \leqslant  \vert{}\mu(E) - \mu_N(E)\vert{} + \underbrace{ \left\vert{}\mu_N(E) - \sum_{k=1}^\infty \mu_N(E_k)\right\vert{} }_{ =0 } + \sum_{k=1}^\infty \vert{}\mu_N(E_k) - \mu(E_k)\vert \\
 & \leqslant \epsilon+0 +\epsilon.
\end{align}
$$

