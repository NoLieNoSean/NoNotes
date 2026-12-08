---
id: "595"
date: 2026-10-20
time: 14:05
tags:
  - LIALG
  - Lecture
desc: Root space decomposition
draft: false
---
Recall [[LEC LIALG 12#^ea6750]]. Let $L$ be a semisimple Lie algebra. Since that the adjoint representation of $L$ is faithful, we can work with the linear Lie algebra $\text{ad}(L)$ in place of $L$. Denote the killing form of $L$ by $\kappa$. By [[LEC LIALG 11#^9b6615]], $\kappa$ is nondegenerate. 

---
# The Cartan decomposition

If $L$ consisted entirely of nilpotent elements, then $L$ would be nilpotent by [[LEC LIALG 6#^ad92b6|Engel's theorem]]. This not being the case, we can find $x\in L$ whose semisimple part $x_{s}$ is nonzero. This shows that $L$ possesses nonzero subalgebras consisting of semisimple elements. 

> [!Definition] Toral subalgebras
> A Lie subalgebra $T$ of $L$ is said to be a **toral subalgebra** of $L$ if $T$ consists of semisimple elements. 

> [!Lemma]
> Every toral subalgebra $T\subseteq L$ is abelian. 
> 
> > [!Proof]-
> > For every element $x\in T$, $\text{ad}(x)$ is semisimple. Since $\text{ad}(x)(T)\subseteq T$ for all $x\in T$, $\text{ad}_{T}(x)=\text{ad}(x)|_{T}$. So, for every $x\in T$, there is a basis $B$ of $T$ such that the matrix of $\text{ad}_{T}(x)$ relative to $B$ is diagonal. Hence to prove that $T$ is abelian, it suffices to prove that $0$ is the only eigenvalue of $\text{ad}_{T}(x)$ for all $x\in T$. 
> > 
> > Suppose on the contrary, there are nonzero elements $x, y\in T$ such that $\text{ad}_{T}(x)(y)=ay$ for some nonzero $a\in F$. 
> > 
> > Write:
> > $$
> > \begin{align}
> > \text{ad}_{T}(y)(x) & =[yx]=-[xy]=-\text{ad}_{T}(x)(y)=-ay.
> > \end{align}
> > $$
> > $$
> > \begin{align}
> > (\text{ad}_{T}(y))^{2}(x)=-a[yy]=0.
> > \end{align}
> > $$
> > On the other hand, since $y\in T$, $\text{ad}_{T}(y)$ is semisimple. So, write $x=\sum_{i=1}^{r}x_{i}$, with $\text{ad}_{T}(y)(x_{i})=\lambda_{i}x_{i}$ for some distinct elements $\lambda_{1}, \dots, \lambda_{r}\in F$. Then, $\text{ad}_{T}(y)(x)=\sum_{i=1}^{r}\lambda_{i}x_{i}$, and $(\text{ad}_{T}(y))^{2}(x)=\sum_{i=1}^{r}\lambda_{i}^{2}x_{i}$. Since $(\text{ad}_{T}(y))^{2}(x)=0$, we must have $r=1$ and $\lambda_{1}=0$. Thus, $a=0$, a contradiction. 
> 

Let $H$ be a *maximal* toral subalgebra of $L$. By the above discussion, $H\ne 0$. By the previous lemma, $H$ is abelian. Therefore, $\text{ad}(H)$ is abelian. Further, since $H$ is toral subalgebra every element of $\text{ad}(H)$ is semisimple. 

Thus, $\text{ad}(H)$ is *simultaneously diagonalizable*. 

For a linear form $\lambda\in H^{*}$, define
$$
L_{\lambda}:=\{ x\in L:[hx]=\lambda(h)x \,\forall h\in H \}.
$$
Clearly, $L_{\lambda}$ is a vector subspace of $L$. Let 
$$
\phi:=\{ \alpha\in H^{*}\setminus \{ 0 \}:L_{\alpha}\ne 0 \}.
$$
Since the vector subspaces $\{ L_{\alpha}:\alpha\in \phi \}\cup \{ L_{0} \}$ are linearly independent and $L$ is finite dimensional, $\phi$ is finite. Note that $0\ne H\subseteq L_{0}=C_{L}(H)$. We have the eigenspace decomposition
$$
L=L_{0}\oplus\bigoplus_{\alpha\in \phi}L_{\alpha}.
$$
This decomposition is called the **Cartan decomposition** relative to $H$. Elements of $\phi$ are called **roots of $L$ relative to $H$**. 

> [!Lemma]
> 1. Let $\alpha, \beta\in \phi \cup \{ 0 \}$. Then we have $[L_{\alpha}, L_{\beta}]\subseteq L_{\alpha+\beta}$. 
> 2. For any $\alpha\in \phi$, $\text{ad}(x)$ is nilpotent for every $x\in L_{\alpha}$. 
> 3. Let $\alpha, \beta\in \phi \cup \{ 0 \}$ be such that $(\alpha+\beta)\ne 0$. Let $K$ be the Killing form of $L$. Then $K(x, y)=0$ for all $x\in L_{\alpha}$ and for all $y\in L_{\beta}$. 
> 
> > [!Proof]-
> > 
> > $(1)$ Let $x\in L_{\alpha}$, $y\in L_{\beta}$ $h\in H$. 
> > $$
> > [h[xy]]=[[hx]y]+[x[hy]]=[\alpha(h)x, y]+[x, \beta(h)y]=(\alpha+\beta)(h)[xy]
> > $$
> > Hence, $[L_{\alpha}L_{\beta}]\subseteq L_{\alpha+\beta}$. 
> 

> [!Corollary]
> The restriction of $\kappa$ to $L_{0}$ is nondegenerate. 

^a8431c

We will need the following trivial lemma from linear algebra:

> [!Lemma]
> If $x, y$ are commuting endomorphisms of a finite dimensional vector space, with $y$ nilpotent, then $xy$ is nilpotent; in particular, $\mathrm{Tr}(xy)=0$. 

> [!Proposition]
> Let $H$ be a maximal toral subalgebra of $L$. Then $H=C_{L}(H)$. 

^b077a8

It follows form [[#^a8431c]] and [[#^b077a8]] that

> [!Corollary]
> The restriction of $\kappa$ to $H$ is nondegenerate. 

^160f5f

[[#^160f5f]] allows us to identify $H$ with $H^{*}$: to $\alpha\in H^{*}$ corresponds the unique element $t_{\alpha}\in H$ satisfying $\alpha(h)=\kappa(t_{\alpha}, h)$ for all $h\in H$. In particular, $\phi$ corresponds to the subset $\{ t_{\alpha}:\alpha\in \phi \}\subseteq H$.  

## Orthogonality properties

> [!Proposition]
> 1. $\phi$ spans $H^{*}$. 
> 2. If $\alpha\in \phi$, then $-\alpha\in \phi$. 
> 3. Let $\alpha\in \phi$, $x\in L_{\alpha}$, $y\in L_{-\alpha}$. Then $[xy]=\kappa(x, y)t_{\alpha}$. 
> 4. If $\alpha\in \phi$, then $[L_{\alpha}, L_{-\alpha}]$ is one dimensional, with basis $t_{\alpha}$. 
> 5. $\alpha(t_{\alpha})=\kappa(t_{\alpha}, t_{\alpha})\ne 0$ for $\alpha\in \phi$. 
> 6. If $\alpha\in \phi$ and $x_{\alpha}$ is any nonzero element of $L_{\alpha}$, then there exists $y_{\alpha}\in L_{-\alpha}$ such that $x_{\alpha}, y_{\alpha}, h_{\alpha}=[x_{\alpha}y_{\alpha}]$ span a three dimensional simple subalgebra of $L$ isomorphic to $\mathfrak{sl}(2, F)$ via
> 	$$
> 	x_{\alpha}\mapsto \begin{pmatrix}
> 	0 & 1 \\
> 	0 & 0 
> 	\end{pmatrix}, \quad 
> 	y_{\alpha}\mapsto \begin{pmatrix}
> 	0 & 0 \\
> 	1 & 0
> 	\end{pmatrix}, \quad 
> 	h_{\alpha}\mapsto \begin{pmatrix}
> 	1 & 0 \\
> 	0 & -1 
> 	\end{pmatrix}.
> 	$$
> 7. $h_{\alpha}=\Large \frac{2t_{\alpha}}{\kappa(t_{\alpha}, t_{\alpha})}$, $h_{\alpha}=-h_{-\alpha}$. 

[!Proof]-
1. Use duality to obtain $[h, L_{\alpha}]=0$ for all $\alpha\in \phi$, then $[hL]=0$. 
2. Suppose not, and obtain $\kappa(L_{\alpha}, L)=0$. 
3. Show that $H$ is orthogonal to $[xy]-\kappa(x, y)t_{\alpha}$. 
4. show that $[L_{\alpha}L_{-\alpha}]\ne 0$, use part (3).
5. Suppose $\alpha(t_{\alpha})=0$, find $x\in L_{\alpha}, y\in L_{-\alpha}$ with $\kappa(x, y)=1$. Then $[xy]=t_{\alpha}$. $S$ is solvable. So, $[SS]$ is nilpotent, and $\text{ad}_{L}(t_{\alpha})$ is nilpotent (and semisimple) and hence zero. $Z(L)\ne 0$. 
6. 

## Integrality properties

> [!Proposition]
> 1. $\alpha\in \phi$ implies $\dim L_{\alpha}=1$. In particular, $S_{\alpha}=L_{\alpha}+L_{-\alpha}+H_{\alpha}$, where $H_{\alpha}=[L_{\alpha}, L_{-\alpha}]$. For a given $x_{\alpha}\in L_{\alpha}$, there exists unique $y_{\alpha}\in L_{-\alpha}$ satisfying $[x_{\alpha}y_{\alpha}]=h_{\alpha}$. 
> 2. If $\alpha\in \phi$, the only nonzero scalar multiples of $\alpha$ which are roots are $\alpha$ and $-\alpha$. 
> 3. If $\alpha, \beta\in \phi$, then $\beta(h_{\alpha})\in \phi$, and $\beta-\beta(h_{\alpha})\alpha\in \phi$. $\beta(h_{\alpha})=r-q$.
> 4. If $\alpha, \beta, \alpha+\beta\in \phi$, then $[L_{\alpha}, L_{\beta}]=L_{\alpha+\beta}$.
> 5. Let $\alpha, \beta\in \phi$, $\beta\ne \pm\alpha$. Let $r, q$ be the largest integers for which $\beta-r\alpha$, $\beta+q\alpha$ are roots. Then all $\beta+i\alpha\in \phi$ for $-r\leqslant i\leqslant q$, and $\beta(h_{\alpha})=r-q$. 
> 6. $L$ is generated (as a Lie algebra) by the root spaces $L_{\alpha}$. 

[!Proof]-

Fix $\alpha\in \phi$, $S_{\alpha}$ defined from any nonzero $x_{\alpha}\in L_{\alpha}$. Consider the $S_{\alpha}$ action on $L$ via ad. 

First, let $M$ be the subspace of $L$ spanned by $H$ along with all roots of the form $L_{c\alpha}$, $c\ne 0$. 
1. This is an $S_{\alpha}$-submodule of $L$. 
2. the weights of $h_{\alpha}$ are $0$ and $2c=c\alpha(h_{\alpha})$. 
3. $S_{\alpha}$ acts trivially on $\ker\alpha$, $S_{\alpha}$ is an irreducible submodule of $M$. 
4. $\ker\alpha$ and $S_{\alpha}$ exhaust the occurrences of the weight $0$ for $h_{\alpha}$. 
5. Thus, only even weights occurring in $M$ are $0, \pm 2$. 
6. So, twice a root is never a root. It follows that $\alpha/2$ is not a root. Thus, $h_{\alpha}$ has no odd weights. 
7. The classification of $S_{\alpha}$-modules yields $M=H+S_{\alpha}$. 
8. It follows that $\dim L_{\alpha}=1$, and the only multiples of $\alpha$ which are roots are $\pm \alpha$. 

Next, examine how $S_{\alpha}$ acts on the rest of $L$. 
1. Fix $\beta$, $\beta\ne \pm \alpha$. 
2. Set $K=\sum_{\beta +i\alpha}L_{\beta+i\alpha}$. 
3. $K$ is an $S_{\alpha}$-submodule of $L$ with one dimensional weight spaces of integral weights $\beta(h_{\alpha})+2i$ ($i\in \mathbb{Z}$ such that $\beta+i\alpha\in \phi$). Since both $0$ and $1$ cannot appear as weights of this form, we have that $K$ must be *irreducible*. ...

