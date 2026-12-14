# Computing Class Numbers Modulo Four for Negative Prime Discriminants in Expected Polynomial Time

**Kaiyi Zhang**  
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Abstract

For every prime $p>3$ with $p\equiv 3\pmod 4$, we give a classical Las Vegas algorithm that computes the ideal class number of $\mathbb Q(\sqrt{-p})$ modulo four in expected time polynomial in $\log p$. It also computes the residue of $((p-1)/2)!$ modulo $p$. Mordell's congruence reduces the problem to the quadratic character of a binomial coefficient. We recover the coefficient itself from the mixed derivative of the logarithm of a section on the fourth power of the elliptic curve $y^2=x^3-x$. A Gaussian integer matrix embeds Frobenius into a separable isogeny with a smooth polarization multiplier chosen independently of the class group. We construct homogeneous lifts of its small isogeny factors by interpolation on prime-to-characteristic torsion. A final calibration fixes all input-dependent scaling, which is essential for the derivative. The bit bound is unconditional and makes no assumptions on the factorization of the class number or of $p\pm1$.

## 1. The problem and the result

Let $p=4k+3>3$ be prime, let $m=2k+1=(p-1)/2$, and write $h(-p)$ for the order of the ideal class group of $\mathbb Q(\sqrt{-p})$. Its discriminant is $-p$. The class number is odd, so computing it modulo four amounts to distinguishing two possibilities.

**Theorem 1.** Given $p$ in binary, a classical Las Vegas algorithm computes all three quantities

$$
  \binom{m}{k}\bmod p,\qquad m!\bmod p,\qquad h(-p)\bmod 4
$$

in expected $\operatorname{poly}(\log p)$ bit operations. The bound is unconditional. The excluded prime $3$ has $h(-3)=1$.

The input is a prime. We use no information about the class group and require no smoothness of any integer attached to it. The smooth integer used below is a parameter of the algorithm. The result concerns the residue modulo four. It gives no procedure here for computing the full class number or even the next binary digit.

Write $\chi$ for the Legendre symbol modulo $p$. By Wilson's theorem,

$$
 -1\equiv (p-1)!\equiv(-1)^m(m!)^2\pmod p.
$$

Thus $m!$ is represented modulo $p$ by a unique sign $s\in\{1,-1\}$. Mordell's congruence [1, Theorem 1] gives $h(-p)\equiv-s\pmod4$. Since $4(k+1)=p+1$ and $\chi(-1)=-1$,

$$
 \chi\!\left(\binom{m}{k}\right)
  =\chi\!\left(\frac{m!}{(k+1)(k!)^2}\right)=\chi(s)=s.
$$

This gives the reduction

$$
 C=(-1)^k\binom{m}{k}\in\mathbb F_p^\times,
 \qquad
 h(-p)\equiv-(-1)^k\chi(C)\pmod4,                         \tag{1}
$$

where the only work after computing $C$ is a modular exponentiation and a sign choice.

The identity (1) leaves a coefficient with a large index. Our first step is to prescribe a pole on an elliptic curve so that this coefficient becomes a first derivative at a two-torsion point. To produce the pole we use a version of the higher-dimensional isogeny embedding method described by Robert [2, Section 2]. The computational issue is that the desired derivative depends on the common scalar in a tuple of homogeneous coordinates. Knowing only the image point in projective space loses this information. Sections 4 and 5 construct the needed lift, up to a single constant independent of the input, and bound its cost.

## 2. From a pole to a binomial coefficient

Work over $K=\mathbb F_{p^2}=\mathbb F_p(\iota)$, where $\iota^2=-1$. Put

$$
 E:\ y^2=x^3-x,\qquad T=(0,0),\qquad z=-x/y.
$$

Let $O$ be the point at infinity. The uniformizer $z$ at $O$ satisfies $z(-P)=-z(P)$. At $T$, the coordinate $y$ is a uniformizer.

**Lemma 2.** Suppose $g\in K(E)$ is regular away from $O$ and has expansion $g=-z^{-p}+O(1)$ at $O$. In the ring $K[\epsilon]/(\epsilon^2)$, let $P_\epsilon=(0,\epsilon)$. Then

$$
                   [\epsilon]g(P_\epsilon)=C.                      \tag{2}
$$

**Proof.** Introduce the polynomial

$$
            G(X)=\sum_{j=0}^k(-1)^j\binom mj X^{2(k-j)}.
$$

Since $p=2m+1$ and $m-1=2k$, the following is an identity of Laurent expansions at $O$.

$$
 \begin{aligned}
 -z^{-p}
 &=\frac{y^p}{x^p}
   =y\frac{(x^3-x)^m}{x^p}\\
 &=y\sum_{j=0}^m(-1)^j\binom mj x^{m-1-2j}
   =yG(x)+O(z).
 \end{aligned}                                                       \tag{3}
$$

Indeed, the first term omitted from the polynomial part is a multiple of $y/x^2$, which has order one at $O$. Each later term has strictly larger order. Consequently $g-yG(x)$ is regular everywhere. The dimension statement $L(0)=K$ on the projective curve gives $g=yG(x)+c$ for some constant $c$. The point $P_\epsilon$ satisfies the equation of $E$, and evaluating at this point gives $c+\epsilon G(0)$. This proves (2). $\square$

The polynomial $G$ serves only to prove the identity. In particular, we will never form its coefficient list.

## 3. Producing the pole on a product of four elliptic curves

### 3.1. The polarized endomorphism

Let $F(P)=(x(P)^p,y(P)^p)$ be the base change to $K$ of the Frobenius endomorphism of the curve over $\mathbb F_p$. Define $I(x,y)=(-x,\iota y)$. The terms for $x$ and $-x$ in the character sum for $\#E(\mathbb F_p)$ cancel, so this cardinality is $p+1$. The Frobenius characteristic equation and the identity $\widehat F F=[p]$ yield

$$
         F^2=[-p],\qquad \widehat F=-F,\qquad
         I^2=[-1],\qquad FI=-IF.                                  \tag{4}
$$

For a Gaussian integer $a=u+vi$, use $a$ also for the endomorphism $[u]+[v]I$. Its dual is $\bar a$, and $Fa=\bar a F$. Its tangent multiplier is $a_*=u+v\iota$ since $z(IP)=\iota z(P)$.

Multiply distinct primes $\ell\ge5$ in increasing order, omitting $p$, until their product $N$ first exceeds $p$. In particular $N$ is squarefree and $\gcd(N,6p)=1$. Use the unconditional algorithm of Pollack and Treviño [3, Section 4] to express $N-p$ as four squares. Pair the four integers to give $a,b\in\mathbb Z[i]$ with

$$
                      a\bar a+b\bar b=N-p.
$$

After exchanging $a$ and $b$ if necessary we have $\alpha=a_*\ne0$, since $p\nmid N$.

On $A=E^4$ take the product principal polarization. Let $1_2$ denote the $2\times2$ identity matrix and put

$$
 Q=\begin{pmatrix}a&b\\-\bar b&\bar a\end{pmatrix},\qquad
 \Phi=\begin{pmatrix} Q&-F1_2\\-F1_2&Q^{\mathsf T}\end{pmatrix}.
$$

Here matrix multiplication uses composition of endomorphisms. With $\dagger$ denoting the polarized adjoint,

$$
 \Phi^\dagger=
 \begin{pmatrix}\bar Q^{\mathsf T}&F1_2\\ F1_2&\bar Q\end{pmatrix},
 \qquad \Phi^\dagger\Phi=[N]_A.                                    \tag{5}
$$

Indeed $\bar Q^{\mathsf T}Q=\bar Q Q^{\mathsf T}=(N-p)1_2$. The upper right block vanishes by $FQ^{\mathsf T}=\bar Q^{\mathsf T}F$ and the lower left by $FQ=\bar QF$. These identities explain the transpose in the bottom right block of $\Phi$.

Write $\Theta$ for the sum of the four coordinate origin divisors on $A$ and $\mathcal L=\mathcal O_A(4\Theta)$. Formula (5) gives

$$
 \deg\Phi=N^4,\qquad \ker\Phi\subset A[N],\qquad
              \Phi^*\mathcal L\simeq\mathcal L^{\otimes N}.          \tag{6}
$$

In fact $(\deg\Phi)^2=\deg[N]_A=N^8$. The kernel is étale since $p\nmid N$. To see the line bundle assertion, the two symmetric bundles $\Phi^*\mathcal O_A(\Theta)$ and $\mathcal O_A(N\Theta)$ have the same polarization homomorphism. Their ratio belongs to $\operatorname{Pic}^0(A)$ and is symmetric, hence is killed by two. Taking fourth powers removes it.

### 3.2. A logarithmic derivative of one section

Use the ordered basis $(1,x,y,x^2)$ for $H^0(E,\mathcal O_E(4O))$ and its external tensor product on $A$. The section denoted by $1$ has zero divisor $4O$. The section $s=x^2+1$ is nonzero at $O$ since its expression in the local frame $x^2$ is $1+x^{-2}$.

Restrict the inputs of $\Phi$ to $(P,O,R,O)$. The four outputs are

$$
                  (aP-FR,-\bar bP,-FP+aR,bR).                     \tag{7}
$$

Pull back the section $s\boxtimes s\boxtimes 1\boxtimes s$ under $\Phi$ using (6). Denote its expression on these inputs by $H(P,R)$, using the frame $(x(R)^2)^N$ near $R=O$, fixed frames on the two constant inputs, and a local frame independent of $R$ for the $P$ input. Define the rational function

$$
 g(P)=\frac{1}{4\alpha}\,
        \frac{\left.\partial_{z_R}H(P,R)\right|_{R=O}}{H(P,O)},
       \qquad z_R=z(R).                                           \tag{8}
$$

We take this derivative in the local expansion before restriction. Equivalently, the numerator is the linear coefficient in $z_R$. A change of frame on the first input cancels in the ratio. A different choice of isomorphism in (6) multiplies $H$ by a constant, also immaterial. The denominator is nonzero at $P=T$ as checked below.

**Lemma 3.** The function (8) satisfies the hypotheses of Lemma 2.

**Proof.** Locally choose nonvanishing frames at all four outputs. Expressing the pullback via these frames introduces an invertible regular factor. Its logarithmic derivative is regular. Thus only zeros of the output sections can contribute poles.

Since $z(FR)=z_R^p$, the first output of (7) is independent of $R$ modulo $z_R^2$. The second output is independent of $R$ identically. In a local frame each of these two section factors has zero linear coefficient in $z_R$. Even if its constant coefficient vanishes at a particular $P$, it cancels from (8) as a rational function. The fourth factor is nonzero along $R=O$. The third factor can vanish there only when $FP=O$, which forces $P=O$ on geometric points.

Set $u=z(P)$ and $w=z(-FP+aR)$ near $(O,O)$. The third section in its local frame is $w^4$ times a unit. At $R=O$,

$$
       w=-u^p,\qquad
       \partial_{z_R}w=\alpha\bigl(1+O(u^{2p})\bigr).
$$

The first equality uses the oddness of $z$. For the second, write the invariant differential as $dx/(2y)=f(z)\,dz$ with $f(z)=1+O(z^2)$. Translation invariance gives $f(w)\partial_{z_R}w=\alpha f(z_R)$. Substituting in (8) now yields

$$
                  g(P)=-u^{-p}+O(1).
$$

This is the only pole. $\square$

### 3.3. A four-dimensional coefficient ring

Now work over the ring

$$
          \mathcal R=K[\epsilon,t]/(\epsilon^2,t^2).
$$

Use the point $P_\epsilon$ of Lemma 2 and let $R_t$ be the point at the first infinitesimal neighborhood of $O$ with $z(R_t)=t$. With the indicated frames their coordinate columns are

$$
           (1,0,\epsilon,0)^{\mathsf T},\qquad
           (0,0,-t,1)^{\mathsf T}.
$$

Indeed $y/x^2=-z+O(z^3)$ at $O$. Write

$$
       H(P_\epsilon,R_t)=h_{00}+h_{10}\epsilon+h_{01}t
                                      +h_{11}\epsilon t .
$$

We have $h_{00}\ne0$. The point $T$ is fixed by $I$, so every Gaussian integer multiple of $T$ belongs to $\{O,T\}$. The section $s$ is nonzero at both points. At $P=T$ and $R=O$, the third output is $-FT=T$, where the section $1$ is nonzero. The other three factors use $s$.

Combining Lemmas 2 and 3 with division in $K[\epsilon]/(\epsilon^2)$ gives

$$
        \boxed{\displaystyle
        C=\frac{h_{11}h_{00}-h_{10}h_{01}}{4\alpha h_{00}^2}.}       \tag{9}
$$

There is no need to differentiate on the quotient ring. The two first-order coefficient extractions implement (8) and (2).

Formula (9) pinpoints the need for homogeneous evaluation. For example, multiplying the section expression by $1+\lambda\epsilon t$ leaves the corresponding projective point unchanged but adds $\lambda/(4\alpha)$ to the right side of (9). By contrast, a fixed nonzero scalar cancels. Our algorithm obtains coordinate polynomials for complete linear systems and retains their common factors.

## 4. Constructing the homogeneous evaluation

We detail the construction because an algorithm for evaluating $\Phi$ on points alone would not justify (9). All geometric assertions in this section may first be made over an algebraic closure of $K$. We explain how to work over small finite extensions in the construction.

### 4.1. A chain of polarized quotients

For each $\ell\mid N$ put $H_\ell=A[\ell]\cap\ker\Phi$. By (6) and squarefreeness of $N$, each $H_\ell$ has order $\ell^4$ and the full kernel is their direct sum. Evaluating the defining matrix of $\Phi$ on $A[\ell]$ uses only integer group operations, $I$ and coordinate powering by $p$. This finds $H_\ell$ without evaluating any of the sections of (8).

Each $H_\ell$ is maximal isotropic for the Weil pairing of the principal polarization on $A[\ell]$. Indeed translations by $\ker\Phi$ lift compatibly to the pullback bundle in (6). The corresponding theta group commutator is trivial on the kernel. On $A[\ell]$ this commutator is the principal Weil pairing raised to $4N/\ell$, which is invertible modulo $\ell$. The order of $H_\ell$ is the square root of the order of $A[\ell]$.

Take the quotients by these groups successively, using their images under the previous quotients. Let $Y$ be the current principally polarized fourfold, let $\mathcal M$ be a symmetric representative of its polarization, and put $L=\mathcal M^{\otimes4}$. Write $H$ for the image of the next $H_\ell$. The previous polarization multiplier is prime to $\ell$, so it preserves the isotropy and order of this group. Let $q:Y\to Y'=Y/H$ denote the next quotient.

For clarity, isotropy supplies the principal polarization on $Y'$. The theta group of $\mathcal M^{\otimes\ell}$ has trivial commutator on $H$. Over the algebraic closure one may lift a basis of $H$ to commuting elements and rescale their $\ell$-th powers to one. This gives descent data for the line bundle [4, Theorem 8.10 and Corollary 8.11]. The descended polarization has degree $\ell^8/(\ell^4)^2=1$. Taking a symmetric representative $\mathcal M'$ of that principal polarization and putting $L'=(\mathcal M')^{\otimes4}$ gives

$$
                           q^*L'\simeq L^{\otimes\ell}.            \tag{10}
$$

As in (6), taking the fourth power removes the possible two-torsion ambiguity between symmetric representatives. The following steps compute the image of $H^0(Y',L')$ under (10) directly. They do not require equations for $\mathcal M'$ or for the abstract quotient.

### 4.2. Interpolation on marked points

Inductively, we have the embedding of $Y$ by a basis of all sections of $L$, expressed through the previous maps starting at $A$. We can list the images of the points of $A[8\ell]$ in these coordinates. They give precisely $Y[8\ell]$, with no repetitions, since the previous quotient degree is prime to $8\ell$. The labels on the original points let us perform addition, translation and negation on this finite list. In particular, the subgroup $H$ is marked.

We use two facts about the embedding.

1. The fourth power of an ample line bundle on an abelian variety is very ample and normally generated. In particular monomials of degree $j$ in our current coordinates span $H^0(Y,L^{\otimes j})$. For normal generation in positive characteristic see [5, p. 2] and the references there.
2. Restriction of $H^0(Y,L^{\otimes 2\ell})$ to $Y[8\ell]$ is injective. In fact the latter group is exactly the kernel of the polarization of $\mathcal M^{\otimes 8\ell}$. The subspace of sections vanishing there is invariant under the theta group. The space of sections has dimension $(8\ell)^4$ by Riemann–Roch for ample bundles on abelian varieties. This equals the dimension of the irreducible representation of weight one [4, Theorem 8.32], so the action is irreducible. The vanishing subspace cannot be the whole space because the bundle is generated by global sections. The same injectivity holds for every $j\le 2\ell$ by multiplying a putative vanishing section by a nonzero section of the complementary power.

Use evaluations on the marked points to select a monomial basis of $H^0(Y,L^{\otimes\ell})$. Choosing arbitrary nonzero coordinate representatives of the marked points is harmless at this interpolation step. For each point this choice only rescales the corresponding row of an evaluation matrix by a nonzero factor.

Let $v(P)$ denote the coordinate column in this new basis. For $U\in H$, translation by $U$ has a projective matrix $M_U$, since it preserves the isomorphism class of $L^{\otimes\ell}$. Negation likewise has a matrix $J$. To find $M_U$ impose the linear equations on an unknown matrix $M$

$$
                 Mv(P)\wedge v(P+U)=0
                 \qquad(P\in Y[8\ell]).
$$

For $J$ replace $P+U$ by $-P$. Each system has a one-dimensional solution space. To prove this, let $M_0$ be the true invertible matrix. For any solution the components of $Mv(P)\wedge M_0v(P)$ are sections of $L^{\otimes 2\ell}$ vanishing on the marked set, so they vanish identically. Every point of the embedded variety is then an eigenline of $M_0^{-1}M$, allowing the eigenvalue zero. The variety is irreducible and spans the ambient projective space. It cannot lie in a finite union of proper eigenspaces. Thus $M$ is a scalar multiple of $M_0$.

### 4.3. Choosing the translation scalars

Take nonzero matrix representatives and write $M=M_U$. There are nonzero scalars $u,v,w$ such that

$$
          M^\ell=u\,\mathrm{Id},\qquad J^2=v\,\mathrm{Id},\qquad
                       (MJ)^2=w\,\mathrm{Id}.
$$

These equations express the corresponding relations of translations and inversion in projective space. They imply $JMJ^{-1}=(w/v)M^{-1}$ and $u^2=(w/v)^\ell$. Hence

$$
        \widetilde M_U=u^{-1}(w/v)^{(\ell-1)/2}M                    \tag{11}
$$

satisfies $\widetilde M_U^\ell=\mathrm{Id}$ and $J\widetilde M_U J^{-1}=\widetilde M_U^{-1}$. This lift is unique because the ratio of two such lifts is both a square root and an $\ell$-th root of unity, and $\ell$ is odd. In particular (11) requires no root extraction.

Isotropy makes the lifts commute. Their multiplication law follows from uniqueness applied to the product. They coincide with the lifts from (10), since that linearization has order dividing $\ell$ on each element and is compatible with inversion by symmetry of $L'$. The scalar used to lift inversion does not affect conjugation.

Take the space of row vectors $r$ satisfying $r\widetilde M_U=r$ for every $U\in H$. By descent this is exactly $q^* H^0(Y',L')$. Its dimension is $4^4=256$. A basis gives the new homogeneous coordinate polynomials of degree $\ell$ in the preceding coordinates. There are no common zeros on $Y$.

The choices of symmetric representatives used to prove (10) were geometric. The computation itself descends to $K$. The subgroup $H$ is Galois stable, the monomial basis can be chosen from monomials over $K$, and Galois conjugation permutes the lifts in (11) by uniqueness. The invariant subspace therefore has a reduced row echelon basis over $K$. This proves the inductive assertion on coordinate maps and permits a separate torsion field for each step.

### 4.4. Identifying the last target

Let $\psi:A\to Y_{\mathrm{end}}$ be the chain constructed above. Its kernel equals $\ker\Phi$, so there is a group isomorphism $\theta:Y_{\mathrm{end}}\to A$ with $\theta\psi=\Phi$. It preserves principal polarizations because their pullbacks under $\psi$ agree, and an isogeny is invertible in the rational homomorphism category. The fourth powers of the symmetric representatives correspond under $\theta$. Thus $\theta$ is induced by a projective matrix in our embeddings.

Determine this matrix up to scalar by comparing $\psi(P)$ with $\Phi(P)$ for $P\in A[3]$. Both maps take the three-torsion bijectively to the three-torsion of their targets, since $3\nmid N$. Here the needed injectivity of restriction for $\mathcal L^{\otimes 2}$ on $A[3]$ follows on each factor because a nonzero section of degree eight cannot vanish on nine distinct points. Tensoring the four restriction maps preserves injectivity. Transport across the true $\theta$ gives the same property on the last target. The argument with the exterior product in Section 4.2 now gives uniqueness of the calibration matrix up to scalar. Normalizing a nonzero entry to one makes the result Galois invariant.

Finally, compose the homogeneous coordinate polynomials and the last matrix, without cancelling factors. On $A$ this gives a tuple of sections of $\mathcal L^{\otimes N}$ with no common zero. Under (6) the true pullbacks of the original coordinate sections give another such tuple. They induce the same map to projective space, so their local ratios glue to an invertible regular function on $A$. It is a constant since $A$ is proper and geometrically connected. This proves that the composition computes every coefficient required by (9) up to the same constant. It also explains why projective rescaling is legitimate on marked points for interpolation but must be avoided during the final evaluation over $\mathcal R$.

## 5. Algorithm and bit complexity

The algorithm proceeds in the following order.

1. Construct $K$, $N$, $a$, $b$ and $\Phi$ as in Section 3.1.
2. For each $\ell\mid N$, mark the kernel of $\Phi$ on $A[\ell]$ and compute the corresponding small quotient in the order of Section 4. Use the three-torsion comparison to recover the final projective matrix.
3. Evaluate the resulting chain on the tensor of the coordinate columns of $(P_\epsilon,O,R_t,O)$ over $\mathcal R$. The column at $O$ is $(0,0,0,1)^{\mathsf T}$. Apply the linear functional for $s\boxtimes s\boxtimes 1\boxtimes s$ and read off the four coefficients of $H$.
4. Recover $C$ by (9), then $\binom{m}{k}=(-1)^k C$ in $\mathbb F_p$. Compute its Legendre symbol $s_0$ by modular exponentiation. Return $s_0$ as the representative of $m!\bmod p$ and $-s_0\bmod4$ as the class number residue.

We give the bounds in the bit model. Put $d=\lceil\log_2 p\rceil$. The elementary Chebyshev bounds on the sum of the logarithms of primes imply that the last prime used in $N$ is $O(d)$. The product before this last multiplication is at most $p$, so $\log N=O(d)$. The primes can be generated by trial division in polynomial time in $d$. The four-square procedure in [3] takes an expected polynomial number of arithmetic operations on integers of $O(d)$ bits. Its output is directly verifiable. Every Gaussian integer used in (5) has components of $O(d)$ bits.

### 5.1. Torsion fields

For $n=8\ell$ or $n=3$, the arithmetic Frobenius of $K$ acts on $E[n]$ by $F^2=[-p]$. Thus all points of $E[n]$ lie in the extension of $K$ of degree $\varphi(n)\le n$, where $\varphi$ is Euler's totient function. In this application $n$ is given factored and prime to $p$. The field elements therefore require $O(d^2)$ bits. Integer multiplication on a point uses repeated doubling, and $F$ on its coordinates uses repeated squaring.

The standard division polynomials have degrees $O(n^2)$ and are constructed by their recurrences in polynomial time in $n$ and $d$. For even $n$, when using the polynomial obtained by dividing the division polynomial by $2y$, add the two-torsion separately. Include the origin and recover both possible ordinates at each abscissa. This lists $n^2$ points on $E$ and hence $n^8$ on $A$. A kernel at a new prime is evaluated on the original product and its marked points are moved forward by the preceding maps. The separate fields need never be combined.

For completeness, the field operations needed here admit elementary zero-error randomized constructions. With $q=|K|$ and $e=\varphi(n)$, sample monic polynomials of degree $e$ over $K$ and test irreducibility using gcds with $X^{q^j}-X$ for $1\le j\le\lfloor e/2\rfloor$, computing powers modulo the candidate. For $e>1$ at most $\sum_{j\le e/2} q^j$ elements of $\mathbb F_{q^e}$ lie in proper intermediate fields, and each monic irreducible polynomial of degree $e$ accounts for $e$ elements of full degree. The expected number of trials is $O(e)$. Over this extension the torsion polynomials split completely. Taking a gcd with $X^{q^e}-X$ removes multiplicities. A uniformly random residue polynomial modulo a squarefree split factor has independent uniform values at its roots. Raising it to $(q^e-1)/2$ and separating the values $0,1,-1$ by gcds splits a factor of degree at least two with probability bounded below by an absolute positive constant. The ordinate equations can be treated in the same way. Only modular powers of the indicated large exponents are needed.

### 5.2. Linear systems and evaluation

The sizes at one prime $\ell$ are as follows.

| Object | Size |
|---|---:|
| Marked points on the fourfold | $(8\ell)^8$ |
| Points in the small kernel | $\ell^4$ |
| Dimension of the sections of the $j$-th power of $L$ | $(4j)^4$ |
| Entries of one projective matrix in degree $\ell$ | $(4\ell)^8$ |
| Output coordinates of one quotient | $256$ |
| Dimension of the evaluation ring over $K$ | $4$ |

At degree $j\le\ell$, multiply each selected basis monomial of degree $j-1$ by each of the $256$ initial coordinates and select a basis by evaluation. Normal generation and injectivity from Section 4.2 justify this procedure. There are at most $256(4j)^4$ candidates in the step. Each translation matrix can be determined by systems with at most $(4\ell)^8$ unknowns and at most $(8\ell)^8(4\ell)^8$ equations. All linear operations, including finding the common invariants, have sizes polynomial in $d$. Replaying earlier layers on each new torsion list introduces only polynomial overhead.

Evaluate layer by layer in the fixed-dimensional ring $\mathcal R$. The total degree $N$ of the composed coordinate polynomials need never appear as the length of an expanded polynomial. The number of layers and the degree of every individual layer are $O(d)$. Equations (1) and (9) are exact and all randomized subroutines have verifiable outputs. This proves Theorem 1. $\square$

The bounds here are intentionally coarse. Even the single-layer interpolation matrices can be large. The proof gives an asymptotic bit bound without a claim of practical performance.

## 6. What the result measures

Let $r$ count the quadratic nonresidues among $1,\ldots,m$. Then $\chi(m!)=(-1)^r$. Dirichlet's class number formula gives $U=\sum_{j=1}^{p-1} j\chi(j)=-p h(-p)$. Replacing $j$ by the least positive residue of $2j$ gives

$$
  \chi(2)U=2U+p\sum_{j=1}^m\chi(j),\qquad
       (2-\chi(2))h(-p)=m-2r.
$$

The coefficient $2-\chi(2)$ is odd. The sign used in (1) supplies $r\bmod 2$, while recovery modulo eight by this identity would require $r\bmod4$. This locates the extra information needed for that extension and makes no assertion about its complexity.

## Acknowledgment of AI assistance

OpenAI GPT-6, used through Codex, assisted with mathematical exploration, development and checking of the arguments, literature lookup, and preparation of this manuscript. The results are theoretical. No implementation or numerical experiments are reported.

## References

1. Lynn Chua, Benjamin Gunby, Soohyun Park and Allen Yuan. [Proof of a conjecture of Guy on class numbers](https://arxiv.org/pdf/1407.3261#page=1). Theorem 1 records Mordell's congruence.
2. Damien Robert. [Some applications of higher dimensional isogenies to elliptic curves](https://www.math.u-bordeaux.fr/~damienrobert/pro/publications/articles/isogenies_applications.pdf). Section 2 discusses Kani's lemma and higher-dimensional embeddings.
3. Paul Pollack and Enrique Treviño. [Finding the four squares in Lagrange's theorem](https://math.colgate.edu/~integers/sjs15/sjs15.pdf#page=8). *Integers* 18A (2018), article A15, Section 4.
4. Gerard van der Geer and Ben Moonen. [The theta group of a line bundle](https://www.math.ru.nl/~bmoonen/BookAV/ThetaGr.pdf). *Abelian Varieties*, Chapter VIII, Theorem 8.10, Corollary 8.11, Remarks 8.12, and Theorem 8.32.
5. Federico Caucci. [The basepoint-freeness threshold and syzygies of abelian varieties](https://arxiv.org/pdf/1902.07774#page=2). *Algebra & Number Theory* 14 (2020), discussion of projective normality in the introduction.
