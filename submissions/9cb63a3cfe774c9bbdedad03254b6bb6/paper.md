# Factoring from One-Bit Tests at a Common Square, with Applications of Arithmetic Tensor Geometry

**Kaiyi Zhang**  
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Abstract

We give a deterministic nonadaptive reduction from complete integer factorization to one-bit tests of representation by binary quadratic forms in the positive quadrant. On an $n$-bit input, trial division, query generation, and decoding together take $2^{O(\sqrt n)}$ bit operations. Every query uses the same square $N^2$ of the remaining cofactor. The forms are primitive with positive coefficients and discriminant $4D\ell^2$, where $D$ is 2, 3, or 6 and $\ell$ is a prime of $O(\sqrt n)$ bits. Only the distinction between zero and exactly one positive representation matters. Answers on larger counts may be arbitrary. The proof combines three real quadratic norm equations, a subdivision of planar lattices, and reconstruction of a polynomial from unlabelled modular roots. Under Dirichlet GRH we also obtain a positive definite version on the whole integer plane. Neither reduction needs a smoothness hypothesis.

We study two further ways to encode proper divisors. For an elliptic curve family a two-dimensional Cartier calculation gives any requested unrestricted trace moment modulo a prime power in polynomial time in the characteristic, extension degree, precision, and bit length of the moment order. For words in sixteen fixed matrices we prove near-maximal ranks on every contiguous cut, including a bound with simultaneous real and modular errors. Under stated spectral properties from arithmetic tensor geometry, the ordinary spectral value of the word tensor on the unit circle is $4\log_2 N+o(\log N)$. These bounds concern representations of all witnesses. The cost of the one-bit test and a classical smoothness-free $L_N[1/2,O(1)]$ factoring algorithm remain open in this work.

## 1. What must be computed?

Consider the following three forms.

$$
\begin{aligned}
 Q_2(u,v)&=u^2+4uv+2v^2,\\
 Q_3(u,v)&=u^2+6uv+6v^2,\\
 Q_6(u,v)&=u^2+6uv+3v^2.
\end{aligned} \tag{1}
$$

For example, $Q_2(49,42)=119^2$. Taking the greatest common divisor of 42 and 119 gives 7. There are three more positive solutions for this same form. Two have second coordinates coprime to 119. A decision procedure need not reveal any of their coordinates. How can its answers identify the useful points?

The key is to put all solutions into residue classes of their slopes. A prime that separates the points gives more occupied classes than a prime that misses a point or identifies two points. The largest number of reported classes therefore selects good primes, even if the answers for classes with several points are unreliable. At different primes we may see the same points in unrelated orders. We recover a polynomial whose roots are the squares of the second coordinates. Its coefficients can be matched across primes without matching individual points.

### 1.1 The one-bit theorem

Write $M$ for the original input, $n=\lfloor\log_2 M\rfloor+1$, and $N$ for the cofactor after the specified trial division. For an integral form $F(X,Y)=AX^2+BXY+CY^2$ with $A,B,C>0$, define the formal power series

$$
                  \Theta_F^+(z)=\sum_{X,Y\ge1}z^{F(X,Y)} .
$$

Its coefficients are finite. We call $F$ primitive if $\gcd(A,B,C)=1$. A permitted answer at $N^2$ is zero if the coefficient is zero and one if it is one. At every larger coefficient either bit is permitted. In particular, coefficient parity and the indicator of a nonzero coefficient are both valid choices.

**Theorem 1 (one square, one auxiliary prime per form).** There is a deterministic algorithm for complete factorization of $M$ with access to the permitted answers. It uses $2^{O(\sqrt n)}$ bit operations apart from the calls, including all preprocessing and writing and reading all queries. All the queries can be listed before receiving any answer. They have the following properties.

1. There is a single cofactor $N$ coprime to 6, and the requested coefficient is always at $N^2$.
2. Each $F$ is primitive with positive coefficients. It has the form $Q_D(Xb_1+Yb_2)$, with $D\in\{2,3,6\}$ and nonnegative integral columns $b_1,b_2$ of determinant a prime $\ell>3$ coprime to $N$. Each column entry is at most $\ell$.
3. The discriminant is $4D\ell^2$. The coefficients have $O(\sqrt n)$ bits.

More precisely, if $N$ coprime to 6 is given with an integer bound $s\ge\Omega(N)$, where $\Omega$ counts prime factors with multiplicity, then the queries and the work outside them are polynomial in $n$ and $3^s$. The additional trial division for this version is unnecessary. In particular, the overhead is polynomial for $s=O(\log n)$.

The theorem is an oracle reduction. A program implementing the test must also terminate within its claimed time on queries outside the promise. A solver that works only when given a certificate of uniqueness would require additional information.

For comparison of bit bounds we use natural logarithms in

$$
 L_M[1/2,c]=\exp\!\left((c+o(1))\sqrt{\ln M\,\ln\ln M}\right).
$$

The overhead is $L_M[1/2,o(1)]$. A uniform test taking $L_N[1/2,c]$ times a fixed polynomial in the numerical coefficients and $n$ would preserve the constant $c$. A bound measured instead at the series index $N^2$ gives at most $\sqrt{2}\,c$. The distinction matters even when only a bit is requested.

### 1.2 Other representations of the same divisors

There are two different costs in these questions. One is the amount of information that suffices to recover a divisor. The other is the cost of obtaining that information from the input. Sections 2–5 treat single bits and small quadratic forms. The rest of the paper studies the distinction in settings where the witnesses have high multiplicity.

| Representation | What suffices for recovery | What we can compute or bound |
|---|---|---|
| Binary quadratic forms | One bit per form at a common square | Nonadaptive reduction and exact decoding |
| Weighted proper divisors | A short interval of even moments | An exact positive semidefiniteness test for the largest proper divisor |
| Elliptic curve traces | Two traces subject to a product congruence | All unrestricted moments of one trace, and a denominator bound for a pointwise congruence filter |
| Words in a fixed matrix alphabet | A word with prescribed absolute trace | Cut ranks with errors and a conditional planar spectrum calculation |
| Auxiliary polynomials on lattices | One bounded integer-valued polynomial on a hidden set | Extraction from its coefficients after two known substitutions |

The principal reduction and the matrix rank bounds are independent of the spectral theory. The planar result states separately which properties of [OpenAI's *Arithmetic tensor geometry*](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026) it uses. Appendix A gives the lattice result for one vector on each side. Section 12 describes finite checks and their scope.

### 1.3 Context

The link between representations, square roots modulo a composite, and factorization is classical. For background and examples see [Zhang, Sections 10–11](https://markdownxiv.github.io/md/2609.00007/). Two features of our problem are important. The representation need not be primitive as a vector, even though the form is primitive. In fact, much of the information is in the content of the vector. Also, the given integer is already a square, so a trivial representation on an axis could mask every interesting one. Both the open quadrant and the treatment of boundary rays below have arithmetic roles.

The passage from parity to search is related to isolation in counting complexity, as in [Valiant and Vazirani](https://ics.uci.edu/~vazirani/ValVaz.pdf#page=1). Here we can deterministically separate a finite set of bounded points by a short list of primes. We also have to implement the separation using the allowed forms. Unrestricted ancillary predicates would change the reduction.

Throughout, arithmetic running times count classical bit operations. We use deterministic polynomial-time primality testing, for example [Agrawal, Kayal and Saxena](https://doi.org/10.4007/annals.2004.160.781). The elementary use of trial division bounds the number of prime factors left in a cofactor. None of the reductions estimates the density of smooth integers, ideals, relations, or group orders.

## 2. Three real quadratic norm equations

Fix $D\in\{2,3,6\}$. Conjugation in $\mathbb Z[\sqrt D]$ is denoted by a prime. The positive units of norm one are generated by $\epsilon_D=c_D+b_D\sqrt D$.

| $D$ | $\epsilon_D$ | $a_D$ |
|---|---|---|
| $2$ | $3+2\sqrt2$ | $2$ |
| $3$ | $2+\sqrt3$ | $3$ |
| $6$ | $5+2\sqrt6$ | $3$ |

To verify the generator assertion, any norm-one unit larger than one has the form $x+y\sqrt D$ with $x,y$ positive integers and $x^2=1+Dy^2$. Checking $1\le y\le b_D$ gives the least such unit. Multiplication by its powers then reduces any positive unit into $[1,\epsilon_D)$.

Define

$$
 \mathcal S_D(N)=\{(u,v)\in\mathbb Z_{>0}^2: Q_D(u,v)=N^2\}.
$$

Writing $x=u+a_D v$ and $y=v$ identifies this set with the positive integral solutions of

$$
 x^2-Dy^2=N^2,\qquad
       1<\frac{x+y\sqrt D}{N}<\sqrt{\epsilon_D}.                    \tag{2}
$$

Indeed, on this hyperbola the upper bound is equivalent to $2Dy^2<(c_D-1)N^2$, hence to $x>a_Dy$ since $a_D^2=D(c_D+1)/(c_D-1)$. The two coordinates $u,v$ are strictly less than $N$. No norm-one element of the field is the upper endpoint. Otherwise its trace would be the rational number $\sqrt{2(c_D+1)}$, which in the three cases is $\sqrt8,\sqrt6,\sqrt{12}$, respectively.

### 2.1 An element of prime absolute norm

**Lemma 2.** Suppose $p>3$ is prime and $D$ is a square modulo $p$. Then there exists $\pi\in\mathbb Z[\sqrt D]$ of norm $p$ or $-p$.

**Proof.** Choose $r^2\equiv D\pmod p$ and a real $C$ with $\sqrt D<C^2<\lceil\sqrt D\rceil$. The rectangle

$$
      0\le s\le\lfloor C\sqrt p\rfloor,\qquad
      0\le t\le\lfloor C\sqrt{p/D}\rfloor
$$

contains more than $p$ lattice points. Two have equal $s-rt$ modulo $p$. Write their nonzero difference again as $(s,t)$. Its norm $s^2-Dt^2$ is nonzero by irrationality of $\sqrt D$, divisible by $p$, and of absolute value less than $\lceil\sqrt D\rceil p$. Only $D=6$ permits absolute value $2p$. Then $s$ is even and division by $2+\sqrt6$ gives the integral element $(-s+3t)+(s/2-t)\sqrt6$ of norm of absolute value $p$. This proves the lemma. $\square$

We call such a $p$ split for $D$. Modulo a split prime, evaluation at the two roots of $D$ identifies the quadratic ring with $\mathbb F_p\times\mathbb F_p$. The image of $\pi$ vanishes in exactly one component. In particular no positive power of $\pi$ is divisible by the rational integer $p$. Put $\rho_p=\pi^2/p$. It has norm one and is positive at both real embeddings.

### 2.2 The exact number of points

**Proposition 3.** For $(N,6)=1$,

$$
   1+2|\mathcal S_D(N)|
       =\prod_{\substack{p^e\parallel N\\(D/p)=1}}(2e+1).           \tag{3}
$$

For every prime $p\mid N$ there is at least one $D$ and a point in $\mathcal S_D(N)$ with $\gcd(v,N)=N/p$.

**Proof.** Allow both signs of $y$, with $x>0$, and take the classes of $(x+y\sqrt D)/N$ modulo multiplication by powers of $\epsilon_D$. The classes are exactly

$$
     \prod_{\substack{p^e\parallel N\\(D/p)=1}}\rho_p^{j_p},
                       \qquad -e\le j_p\le e.                      \tag{4}
$$

Here is a direct proof avoiding an assumption of unique factorization of elements. At a nonsplit prime the ring modulo $p$ is a field. A numerator of norm divisible by $p$ vanishes modulo $p$, so we cancel all $e$ copies of $p$ in the denominator. At a split prime remove any common powers of $p$ from the numerator and denominator. If the denominator still contains $p^j$ with $j>0$, the numerator has norm of valuation $2j$ and vanishes on just one side modulo $p$. Choose $\pi$ or $\pi'$ vanishing on that side. Multiplication by its conjugate gives a numerator divisible by $p$, so division by the chosen element is integral. The quotient cannot itself be divisible by $p$. As long as its norm remains divisible by $p$, it vanishes on the same side, since on the other side the divisor is a unit. Thus one can extract $2j$ copies of the same element. All these divisions are by local units at other primes. What remains after treating every prime is a positive integral unit of norm one.

Conversely, multiplying (4) by $N$ clears its denominators. At each nonzero exponent the denominator $p^{|j_p|}$ survives in lowest terms by the one-sided vanishing, including for negative exponents by conjugation. The same argument applies to the difference of two exponent lists, which proves distinctness modulo units. The zero list gives the identity. Inversion pairs the other lists, and each pair has exactly one representative satisfying (2), by the endpoint calculation. This proves (3).

Every $p>3$ splits for at least one $D$, since $(6/p)=(2/p)(3/p)$. For that $D$ take the pair of lists supported at $p$ with exponent $\pm1$. Its representative in (2) has reduced denominator $p$. In the representation $(x_p+y_p\sqrt D)/p$ we have $p\nmid y_p$, since otherwise $x_p^2-Dy_p^2=p^2$ forces $p\mid x_p$. On rescaling to $N$ this gives $\gcd(v,N)=N/p$, even for $p^2\mid N$. $\square$

In particular $|\mathcal S_D(N)|\le 3^s$ when $\Omega(N)\le s$, by $2e+1\le3^e$. All uses of unknown primes in this section are existence arguments.

### 2.3 When interval queries are available

If one can ask whether a given interval of $v$ contains a solution of (1) at $N^2$, there is a shorter adaptive reduction. Find the first two distinct values, or as many as exist, for each of the three forms by binary search. A $v$ with $\gcd(v,N)>1$ supplies a proper factor. For two distinct points with unit $v$, their corresponding ratios $x/y$ are roots of $D$ modulo $N^2$. Locally at each odd prime power there are exactly two roots if one exists, and each lifts uniquely.

These two ratios cannot agree up to a global sign modulo $N$. Otherwise they would agree up to that same sign modulo $N^2$. Write $\alpha_i=(x_i+y_i\sqrt D)/N$. For an equal sign the coefficient of $\sqrt D$ in $\alpha_1/\alpha_2$ is integral, and for an opposite sign it is integral in $\alpha_1\alpha_2$. A rational real coefficient whose square is one plus $D$ times an integer square is then integral as well. Either case would give an integral norm-one unit. Neither the quotient of two distinct numbers in $(1,\sqrt{\epsilon_D})$ nor their product can be such a unit. The gcd of the cross difference with $N$ therefore splits the input. Proposition 3 guarantees success for a composite. The interval argument uses $O(n)$ queries per split. The main theorem removes these interval queries.

## 3. Reconstructing coordinates without matching the points

This section gives a general reconstruction step. It applies to a definite or indefinite form. Logs in integer size estimates are to base two.

**Lemma 4 (maximal occupancy).** Let $Q$ be an integral binary quadratic form, $W>0$, and $\mathcal A$ a set of at most $K$ integer points $(u,v)$ on $Q(u,v)=W$ with $v>0$ and $|u|,v\le B$, where $B\ge2$. For distinct primes $\ell\nmid W$ we are supplied with a bit for each $t\in\mathbb F_\ell$. The bit must distinguish zero from one point of $\mathcal A$ on $u\equiv tv\pmod\ell$. It may have either value when there are two or more points there. A list of

$$
                J=10(K+1)^2(1+\lceil\log_2 B\rceil)                \tag{5}
$$

such primes suffices to reconstruct the multiset of all $v^2$. The decoding time is polynomial in $K$, $\log B$, $\log W$, the coefficients' bit lengths, and the total size of the supplied tables.

**Proof.** Different points are on different rays. Otherwise the equation with positive right side and the sign of $v$ force the scaling to be one. Thus, writing $k=|\mathcal A|$, the integer

$$
             L=\prod_i v_i\prod_{i<j}(u_i v_j-u_j v_i)
$$

is nonzero. Its base-two logarithmic absolute value is at most $k\log_2 B+\binom{k}{2}(1+2\log_2 B)$. At every prime not dividing $L$, all slopes exist and are different. A point with $v\equiv0\bmod\ell$ cannot lie in a finite slope class, because $\ell\nmid W$.

Let $S_\ell$ be the set of affirmative slopes. Always $|S_\ell|\le k$ since no empty class can be reported as occupied. At every prime not dividing $L$ equality holds. Conversely, equality requires that all $k$ points occur in distinct finite classes. This identifies $k$ as the maximum size and proves that every maximizing table is reliable, irrespective of the responses on multiple occupancy.

For a maximizing prime, $Q(t,1)$ is nonzero at every $t\in S_\ell$. Form the polynomial

$$
             P_\ell(Z)=\prod_{t\in S_\ell}
                 \left(Z-\frac{W}{Q(t,1)}\right)\pmod\ell .         \tag{6}
$$

This is the reduction of the same integer polynomial $P(Z)=\prod_i(Z-v_i^2)$ at every such prime. Repeated roots are harmless. The absolute sum of the integer coefficients is at most $(1+B^2)^k$. The logarithm of the product of the maximizing primes is at least $J-\log_2|L|$, which exceeds $1+k\log_2(1+B^2)$. The Chinese remainder theorem with centered representatives recovers all coefficients uniquely.

For clarity, integer root recovery needs no polynomial factorization oracle. If $f$ is a real-rooted polynomial with no root at zero, the number of sign variations in its coefficient list, ignoring zeros, equals the number of positive roots with multiplicity. Indeed, Descartes' rule applied to $f(Z)$ and $f(-Z)$ gives two upper bounds whose sum is at most the degree. Consecutive nonzero coefficients separated by an exponent gap $g$ contribute at most $g$ to the combined variations. Since every root is real and nonzero, both bounds are exact.

Apply this test to $P(Z+j+1/2)$ to count the roots greater than the integer $j$. Bisect $[1,B^2]$, discarding empty intervals and retaining multiplicities at singleton intervals. There are $O((k+1)\log B)$ tests and each shifted coefficient list, after multiplication by $2^k$, has $O((k+1)\log B)$ bits per entry. This proves the time bound, including $k=0$. $\square$

The choice of a single auxiliary prime per query comes from taking the product in (6) before CRT. A procedure that fixes one prime as a point label and then probes another prime to read digits would ask about composite moduli.

## 4. From slope classes to positive binary forms

### 4.1 A subdivision with small generators

At a prime $\ell\nmid 6N$ and a slope $t$, consider the index-$\ell$ lattice

$$
          L_{\ell,t}=\{(u,v)\in\mathbb Z^2:u-tv\equiv0\pmod\ell\}.
$$

In $L_{\ell,t}\cap[0,\ell]^2$ list the rays of all nonzero points, keeping the nearest lattice point to the origin on each ray. Sort by increasing $v/(u+v)$ using integer cross multiplication. Both coordinate rays occur. For each consecutive pair $b_1,b_2$ we claim

$$
                          \det(b_1,b_2)=\ell .                     \tag{7}
$$

If the two columns generated a proper sublattice of $L_{\ell,t}$, their half-open fundamental parallelogram would contain a nonzero point of $L_{\ell,t}$. Both coordinates of this point in the column basis would be strictly between zero and one by the choice of shortest vectors on the rays. If their sum exceeds one, replace the point by its difference from $b_1+b_2$, taking the sign that leaves both coordinates positive. The resulting point is in the triangle with vertices $0,b_1,b_2$, hence in the original square, on a ray strictly between the two chosen rays. This contradiction proves (7).

In the open sector between these rays the lattice points are precisely $Xb_1+Yb_2$ with $X,Y$ positive integers. The form $F(X,Y)=Q_D(Xb_1+Yb_2)$ has positive coefficients by (1), each $O(\ell^2)$, and discriminant $4D\ell^2$ by the determinant transformation law. A common prime divisor of its coefficients would divide $4D\ell^2$, hence could not divide $N$. Such a form cannot represent $N^2$ and can be omitted.

Count neither coordinate axis. On each internal ray with nearest vector $b$ test directly whether $N^2/Q_D(b)$ is the square of a positive integer. These tests require integer division and integer square root only. Take the OR of the internal-ray results and the sector answers. When a slope class contains zero or one solution, every question in it is within the promise and this OR is correct. For larger classes Lemma 4 tolerates either value. This explains why we can use an OR even when the individual test is implemented by parity.

### 4.2 Completing the reduction

Here is the full procedure. Operations before the line marked *decode* can be scheduled independently of the oracle replies.

1. Divide $M$ by all primes up to $2^{\lceil\sqrt n\rceil}$, including 2 and 3 in all cases, and store their multiplicities. If $N=1$, return. Otherwise $\Omega(N)\le s=\lceil\sqrt n\rceil$. When supplied a bound $s$ for an input already coprime to 6, start with that input as $N$.
2. Take $K=3^s$, $B=N$, and the first $J$ primes above 3 not dividing $N$, with $J$ given by (5). For each of the three forms, each such prime, and each slope build the list from Section 4.1. Record the internal-ray results.
3. Ask all remaining questions at $N^2$ and collect one bit for each question.
4. *Decode.* For each $D$ separately, combine the sector bits and the ray tests, keep tables attaining the maximum occupancy, and apply (6). Recover the second coordinates by integer square roots.
5. Test each $N/\gcd(N,v)$ for primality. For every prime obtained, divide out its full power. Combine with the primes in step 1.

By Proposition 3 all prime divisors are obtained. Other quotients may be composite and are discarded. Each retained prime divides the original input and repeated primes cause no ambiguity.

Trial division costs $2^{O(\sqrt n)}$ bit operations. The largest prime used is polynomial in $J+n$ by the prime number theorem, since at most $n$ primes are excluded by $N$. Direct trial division can generate this list as well. A slope requires at most $(\ell+1)^2$ points before sorting, with $O(\log\ell)$ bits per coordinate. All remaining work, including query construction and decoding, is polynomial in $n$ and $K$. This proves Theorem 1.

### 4.3 Two examples, including an unreliable bit

At $N=119$ and $D=2$ the points in order of increasing $v$ are

$$
                  (79,22),\quad(49,42),\quad(41,48),\quad(17,68).
$$

Their slopes modulo 5 are $2,2,2,4$. Modulo 13 they are $3,12,6,10$. In particular the third point is $(13,13)+7(4,5)$ in a sector for slope 6 modulo 13. It gives the positive representation

$$
                  1183\cdot1^2+832\cdot1\cdot7+146\cdot7^2=119^2.
$$

The second point is on the internal ray generated by $(7,6)$ for slope 12 modulo 13. Omitting the boundary terms would lose it. Reconstruction over the maximizing primes gives

$$
 \begin{aligned}
 P(Z)&=(Z-484)(Z-1764)(Z-2304)(Z-4624)\\
     &=Z^4-9176Z^3+27081616Z^2\\
     &\hspace{1.5em}-29864468736Z+9095869956096 .
 \end{aligned}
$$

The coordinates 42 and 68 give the two primes 17 and 7 through $N/\gcd(N,v)$.

For $N=799$, $D=2$, a collision persists even inside a single open sector. The four points are $(721,40),(391,238),(329,282),(7,558)$. At slope 2 modulo 5 the adjacent rays generated by $(2,1),(5,5)$ give

$$
             14X^2+100XY+175Y^2=799^2 .
$$

Both $(153,17)$ and $(47,47)$ solve it. Its parity and existence bits differ. In either case the table modulo 5 is discarded since modulo 19 all four slopes are finite and distinct.

![The same four positive representations of 799 squared in the real plane and under two modular slope maps. The middle two points share a sector modulo 5 and separate modulo 19.](figures/slopes.png)

*Figure 1.* The shaded sector is the one just described. The infinity symbol denotes a point omitted from the finite slope table. The line segments in panel B identify points for illustration. The decoder has only the unordered sets of reported slopes.

### 4.4 A direct baseline

One exact procedure for a query enumerates $1\le Y\le\lfloor N/\sqrt C\rfloor$ and checks whether

$$
                 B^2Y^2+4A(N^2-CY^2)
$$

is a square with a square root strictly greater than $BY$ and congruent to $BY$ modulo $2A$. It costs $O(N\,\operatorname{poly}(n+\log(ABC)))$ bit operations. A parity implementation can discard each pair of hits. This procedure is adequate for testing small instances. It provides no subexponential bound in the bit length. In particular, the sparseness of the set to be decoded does not by itself give an efficient way to find its occupied classes.

## 5. Positive definite forms on the whole plane

There is a second way to control the signs of the solutions. A positive definite form has a finite shell on the entire plane. To reach all the unknown prime factors we now vary the underlying quadratic field.

**Theorem 5 (Dirichlet GRH).** The conclusion of Theorem 1 concerning deterministic nonadaptive factorization and the $2^{O(\sqrt n)}$ overhead holds with the following tests in its place. For each primitive positive definite form

$$
 F(X,Y)=H\ell^2X^2+2\ell tXY+\frac{t^2+D}{H}Y^2,                    \tag{8}
$$

return zero for no integral representation of $N^2$ and one for exactly two integral representations. Arbitrary answers are allowed at larger counts. Here $D\equiv1\bmod4$ is prime of size $n^{O(1)}$, $3H^2\le4D$, $0\le t<H\ell$, $t^2\equiv-D\bmod H$, and $\ell$ is an auxiliary prime of $O(\sqrt n)$ bits. The discriminant is $-4D\ell^2$, coprime to $N$. Equivalently for the purpose of the reduction, a test for whether the full theta coefficient at $N^2$ is two modulo four suffices.

### 5.1 A short vector at a prime power

Let $p^e\parallel N$ and suppose $(-D/p)=1$ and $p>2\sqrt{D/3}$. Lift a root of $-D$ to $r$ modulo $p^{2e}$ and form the lattice $u\equiv rv\pmod{p^{2e}}$ in the metric $u^2+Dv^2$. Its covolume is $p^{2e}\sqrt D$, and every squared length is an integer multiple of $p^{2e}$.

The shortest squared length is $Hp^{2e}$ with $H\le2\sqrt{D/3}$. To see this, extend a shortest nonzero lattice vector to a basis and subtract an integer multiple of it from the second vector. The projection of the second vector onto the first now has length at most half the first length. The height of this basis parallelogram is at least $\sqrt3/2$ times the first length. The area bound gives the claim.

A shortest vector $(u,v)$ has $p\nmid uv$. If $p\mid v$, both terms of

$$
           (u-rv)(u+rv)+(r^2+D)v^2
$$

are divisible by $p^{2e+1}$, impossible since $0<H<p$. Also $p\nmid r$. Any common divisor of $u,v$ would now be coprime to $p$ and could be cancelled inside the lattice, contradicting minimality if it exceeds one. Thus $\gcd(u,v)=1$ and $\gcd(v,H)=1$.

Assume $\gcd(N,H)=1$, as ensured below. Multiply the vector by $N/p^e$ and choose its overall sign to get

$$
       x^2+D y^2=HN^2,\qquad y>0,\qquad
         \gcd(y,H)=1,\qquad \gcd(y,N)=N/p^e .                      \tag{9}
$$

This is an existence proof. The root modulo $p^{2e}$ is never an input to the algorithm.

### 5.2 Uniform bounds and a slope restriction

Fix $D,H$ and let $\mathcal A$ consist of all points satisfying the first three conditions in (9). For $s=\lceil\sqrt n\rceil$ and $\Omega(N)\le s$,

$$
         |\mathcal A|\le 2\tau(HN^2)^2\le 2H^2\,9^s ,              \tag{10}
$$

where $\tau$ counts positive divisors. Group by $g=\gcd(x,y)$ and divide the coordinates by $g$. This gives a primitive pair $(u,v)$ of norm $R=HN^2/g^2$ with $\gcd(v,R)=1$. There are at most $2\tau(R)$ possible roots $u/v$ of $-D$ modulo $R$ since $D\nmid R$, with at most two roots per odd prime power and at most four at the power of two. The latter bound follows by comparing any two odd roots through the product of their sum and difference. For the same root the determinant of two vectors is divisible by $R$, yet its absolute value is at most $R/\sqrt D<R$. This forces equality of the vectors since $v>0$. The same determinant argument handles $R=1$. Summing over $g$ proves (10).

Fix a prime $\ell\nmid 2DHN$. For each $a\bmod\ell$ enumerate the $t$ in (8) with $t\equiv a\bmod\ell$. The substitution $x=H\ell X+tY$, $y=Y$ transforms (8) at $N^2$ into the first equation of (9). If $\ell\mid t^2+D$, the equation is impossible modulo $\ell$. Otherwise the form is primitive. Indeed, for odd primes dividing $H$ use the middle coefficient since $t$ is a unit there. If $2\mid H$, then $t$ is odd and $t^2+D$ has valuation exactly one at 2, so the last coefficient is odd. The prime $\ell$ is excluded by the last coefficient.

A solution necessarily has $\ell\nmid y$. Also $y$ is coprime to $H$. If $r_0^j\parallel H$ and the prime $r_0$ divides $y$, set $x=ty+Hk$. Then $(t^2+D)y^2+2Hkty+H^2k^2$ is divisible by $r_0^{j+1}$, contradicting $\gcd(N,H)=1$. Hence every pair of opposite solutions has a unique representative with $y>0$. Conversely, each point in $\mathcal A$ with slope $a\bmod\ell$ determines precisely one $t$ by reduction of $x/y$ modulo $H\ell$. Taking the OR over $t$ gives a valid slope bit. No multiplicity from the two signs survives.

Apply Lemma 4 with $W=HN^2$, $B=HN$, $K=2H^2\,9^s$. It allows both signs of $x$ and repeated values of $y^2$. Test each $N/\gcd(y,N)$ for being a prime power, and extract the prime by integer root and primality tests.

### 5.3 Where GRH enters

Let $X_0=(n+1)^6$. Remove primes up to the larger of $X_0$ and $2^{\lceil\sqrt n\rceil}$ from the original input. For each remaining prime $p$, some prime $D\le X_0$ with $D\equiv1\bmod4$ has $(-D/p)=1$, for sufficiently large $n$, under Dirichlet GRH. Indeed the number is

$$
       \frac{\operatorname{Li}(X_0)}4+
              O\!\left(\sqrt{X_0}\log(4pX_0)+1\right).
$$

Expand the two sign conditions using characters modulo $4p$ and apply [Montgomery and Vaughan, Theorem 13.7, equation (13.21)](https://personal.science.psu.edu/rcv4/personal/Publications/MNTI/17.0_pp_419_451_Conditional_estimates.pdf#page=7). The main term dominates since $\log p=O(n)$. This is the only conditional step. Every allowed $D,H$ is tried. Each $p^e$ appears by (9), and the overhead follows from (5) and (10). As a uniform safeguard, if the resulting primes do not exhaust $N$, one can finish by trial division. Under the stated hypothesis that fallback can occur only at bounded input lengths. $\square$

There is a reason the definite version needs a supply of split primes. For a form anisotropic modulo $p$, every representation of $p^2R$ has both coordinates divisible by $p$. Division by $p$ identifies the entire set of representations with that at $R$. The three real fields of Section 2 avoid a simultaneous obstruction through the identity of quadratic characters at $2,3,6$.

## 6. Reading the largest proper divisor from few moments

We now allow an encoding in which the same divisor can have many witnesses. The next theorem applies to both elliptic curves and matrix words. Let $N$ be composite, let $n$ now denote its bit length, and let $p_0$ be its least prime divisor. Suppose an integer $B$ with $2\le B\le p_0$ is known, for instance $B=2$. Use one fixed set of unknown positive integer weights $w_a$ on all divisors $1<a<N$ with $\sum_a w_a\le N^C$ for a known positive integer $C$. Write

$$
      m_j=\sum_{\substack{a\mid N\\1<a<N}} w_a\,a^{2j},\qquad
      \lambda_a=a^2 .
$$

**Theorem 6 (endpoint recovery).** Put

$$
 \ell=\lfloor\log_2 B\rfloor,\qquad
 s=\lceil n/\ell\rceil,\qquad
 k=\left\lceil\frac{(C+4)n+3}{2\ell}\right\rceil .
$$

The $2s+2$ consecutive exact moments starting at $m_k$ suffice to recover $p_0$ deterministically in $\operatorname{poly}(n,C)$ bit operations. No separation assumption on the prime factors is needed.

**Proof.** Set $A=N/p_0$ and $\Lambda=A^2$. Divisors with $\lambda_a>\Lambda/p_0^2$ have $a=N/b$ with $1<b<p_0^2$. Thus each such $b$ is a prime. Let $S$ consist of those primes other than $p_0$. We have $|S|\le s$ and $\prod_{p\in S}p\le N$. The proof uses the polynomial

$$
           P(Y)=\prod_{p\in S}
                    \frac{Y-(N/p)^2}{\Lambda-(N/p)^2}.
$$

It has degree at most $s$, takes value one at $\Lambda$, and for $0\le Y\le\Lambda$ satisfies

$$
       |P(Y)|\le\prod_{p\in S}\frac{1}{1-(p_0/p)^2}
                  \le\prod_{p\in S}p\le N .                        \tag{11}
$$

The product bound keeps the total cost small even when neighboring primes are close.

Construct the Hankel matrices $U=(m_{k+i+j})$ and $V=(m_{k+i+j+1})$ for $0\le i,j\le s$. On a coefficient vector $z$ of a polynomial $P_z$ of degree at most $s$, the two quadratic forms give

$$
  \frac{z^{\mathsf T}Vz}{z^{\mathsf T}Uz}
    =\frac{\sum_a w_a\lambda_a^{k+1}P_z(\lambda_a)^2}
           {\sum_a w_a\lambda_a^k P_z(\lambda_a)^2}
    \le\Lambda
$$

when the denominator is positive. A vanishing denominator forces a vanishing numerator. For the polynomial (11) the denominator is at least $\Lambda^k$, and the surviving smaller labels are at most $\Lambda/p_0^2$. Thus the gap from $\Lambda$ is at most $\Lambda N^{C+2}p_0^{-2k}<1/4$.

Consequently the least integer $t\ge0$ with $tU-V$ positive semidefinite is exactly $\Lambda$. Binary search on $[0,N^2]$ recovers it and $p_0=N/\sqrt\Lambda$. The algorithm never builds $P$. Exact symmetric elimination suffices even when $U$ is singular. Reject negative diagonal entries and zero diagonal entries with a nonzero off-diagonal neighbor, delete zero rows and corresponding columns, and take Schur complements at positive pivots. Input entries have $O((C+2k+4s+2)n)$ bits. The entries during elimination are ratios of minors of the input matrix, whose bit lengths are polynomial by Hadamard's bound. $\square$

For fixed $C$ the maximum queried index and number of moments are $O(n/\log B)$. Trial division up to $2^{\lceil\sqrt{n\log_2 n}\rceil}$ brings both down to $O(\sqrt{n/\log n})$ at the scale of the target running time. The theorem supplies a decoder even when the total number of distinct divisors is much larger.

## 7. A product of two elliptic traces

Let $p$ be an odd prime, $q=p^h$, and

$$
 \mathcal E_q=\{(a,b)\in\mathbb F_q^2:b(a^2-4b)\ne0\}.
$$

For $E=(a,b)$ use the smooth curve $y^2=x^3+ax^2+bx$ including its point at infinity. Let $t(E)=q+1-\#E(\mathbb F_q)$, and write $d(E)=t(E)/2$. We count parameter pairs, so isomorphic models may contribute separately. With the quadratic character $\chi$ extended by zero at zero,

$$
                  t(E)=-\sum_{x\in\mathbb F_q^\times}\chi(x+a+b/x).
                                                                    \tag{12}
$$

Indeed the cubic is $x^2(x+a+b/x)$ away from zero. The point $(0,0)$ has order two, so $d(E)$ is integral. [Hasse's bound](https://math.mit.edu/classes/18.783/2019/LectureNotes8.pdf#page=1) gives $|d(E)|\le\sqrt q$. Every integer $z$ with $|z|<\sqrt q$ and $p\nmid z$ occurs as $d(E)$. The ordinary case of [Waterhouse's theorem, as stated in Agathocleous, Joux and Taufer, Theorem 2.1(a)](https://arxiv.org/pdf/2406.03399#page=3), supplies a curve of trace $2z$. Its group has even order and therefore has a rational point of order two. Completing the square in a Weierstrass model and translating that point to the origin gives a model in the indicated family, including in characteristic three.

### 7.1 Where the factorization information occurs

Take a composite $N$ coprime to 6 and now choose $q=3^h$ to be the largest power of three strictly below $N^2$. Then $N/\sqrt3<\sqrt q<N$ and $q>N$. Consider

$$
 M_j(N)=\sum_{E,F\in\mathcal E_q}
 [\,d(E)d(F)\equiv N\pmod{3q}\,]\,d(E)^{2j}.                        \tag{13}
$$

Here brackets denote an indicator. The difference of the product and $N$ has absolute value at most $q+N<3q$. The congruence is exactly the integer equality, including its sign. Every proper divisor and its complementary divisor have absolute value less than $\sqrt q$, and all are units modulo 3. The labels 1 and $N$ contribute nothing since $N$ is outside the range. Thus (13) is a moment sequence as in Theorem 6, with positive integer weights of total mass less than $q^4<N^8$. A block of $O(n)$ exact moments suffices for splitting. For instance, for $j\le k+2s+1$ in that theorem, residues modulo $3^{(2k+4s+12)n}$ determine the exact values.

### 7.2 What a pointwise filter costs

How much does it cost to replace the congruence in (13) by a polynomial in the residual $x=d(E)d(F)-N$? Put $P=p^c$ and let $p^{-b}A(X)$ with $A\in\mathbb Z_{(p)}[X]$ be integral at the integers $0,\ldots,P-1$. Suppose its value is one modulo $p$ at zero and zero modulo $p$ at each of $1,\ldots,P-1$. Then

$$
                          b\ge v_p((P-1)!).                        \tag{14}
$$

The forward difference of order $P-1$ at zero of the indicator polynomial is a unit, by the sampled values. For $A$ this difference has valuation $b$. Every monomial has such a difference divisible by $(P-1)!$, by its expansion in falling factorials. This proves (14). In particular the precision lost by clearing the denominator grows linearly in $P$ for fixed $p$. This argument concerns a filter required to work at all these arguments. It does not lower-bound a direct calculation of (13).

There is a filter whose cost in lost digits is within a factor $2H-1$ of (14) for target precision $H$. On every integer $x$ let $L(x)=\binom{x-1}{P-1}$. Modulo $p$ this equals $[P\mid x]$, by extracting the coefficient of degree $P-1$ in $(1+T)^{x-1}$ and using $(1+T)^P=1+T^P$ in characteristic $p$. The argument is valid for negative exponents as a formal series. The polynomial

$$
                \sum_{i=H}^{2H-1}\binom{2H-1}{i}
                        L(x)^i(1-L(x))^{2H-1-i}
$$

gives the indicator modulo $p^H$. On residue zero for $L$ each summand vanishes, and on residue one its complement vanishes by the binomial theorem. Clearing denominators costs at most $(2H-1)v_p((P-1)!)$ digits. On expanding in $d(E)d(F)$ every term separates into two unrestricted moments. The next section therefore gives a time bound polynomial in $P,H,h$ and the bit length of the external moment order. In (13) the required $P=3q$ is much larger.

## 8. Computing unrestricted elliptic trace moments

**Theorem 7.** For any odd prime $p$, positive integers $h,H$ and nonnegative integer $r$ given in binary, one can compute

$$
             \sum_{E\in\mathcal E_{p^h}} t(E)^r\bmod p^H             \tag{15}
$$

deterministically in $\operatorname{poly}(p,h,H,\log(2+r))$ bit operations. We use $t^0=1$ also at $t=0$. The bound is polynomial in the numerical characteristic $p$. It is polynomial in $h,H$ and the bit length of $r$ for fixed $p$.

We give the finite-precision details since an unrestricted trace moment is close in form to the missing quantity (13). The calculation uses a Cartier operator and a quotient by a twisted derivative. For the general method of Cartier operators and trace formulas, see [Beukers and Vlasenko, *Dwork Crystals I*](https://arxiv.org/abs/1903.11155). The construction below uses Laurent polynomials, finite precision, and a two-dimensional quotient.

### 8.1 One step and a trace around the orbit

Use formal parameters $A,B$ with $B$ invertible, and put

$$
\begin{gathered}
      g=X+A+B/X,\qquad g'=X+A^p+B^p/X,\qquad G=g'(X^p),\\
      \Delta=G-g^p,\qquad m=(p-1)/2,\qquad
      l_i=\left\lfloor\frac{i+m}{p}\right\rfloor .
\end{gathered}
$$

Here a prime on a function of the parameters indicates the next parameter pair. Every coefficient of $\Delta$ is divisible by $p$. Let $\mathcal C_p(\sum_j c_j X^j)=\sum_j c_{pj}X^j$. It satisfies $\mathcal C_p(G^a P)=(g')^a\mathcal C_p(P)$, which also defines its extension to powers of $G$ in denominators. In the localization obtained by inverting $G$ modulo successive powers of $p$, the element $g$ is also a unit since $g^p=G-\Delta$. Write

$$
        u=g^m(1-\Delta/G)^{-1/2},\qquad u^2=G/g,\qquad
        \mathcal M(f)=\mathcal C_p(u f).
$$

For a cutoff $d$ use the module $V_d$ with basis $X^j/g^d$ for $|j|\le d$. Set $L_d=d-l_d$. For $0\le i\le d$ the following Laurent polynomial represents $G^d g^{-i}u$ modulo $p^{L_d}$.

$$
     R_{d,i}=g^{m+pl_i-i}\sum_{j=0}^{L_d-1}
          \binom{l_i+j-1/2}{j}\Delta^j G^{d-l_i-j}.                 \tag{16}
$$

To see this, replace $g^{-pl_i}$ by $G^{-l_i}(1-\Delta/G)^{-l_i}$. The binomial coefficients are $p$-integral by the product of the series for $(1-Z)^{-l_i}$ and $(1-Z)^{-1/2}$. The exponent $m+pl_i-i$ is between zero and $p-1$. All powers of $G$ in (16) are nonnegative. The identity $R_{d,d}g^{d-i}=R_{d,i}$ holds modulo $p^{L_d}$ even without localization since $G$ has leading Laurent coefficient one.

The step from $V_d$ to $V'_d$ on numerators is $P\mapsto\mathcal C_p(R_{d,d}P)$. Its image still has exponents in $[-d,d]$, as the absolute exponents of $R_{d,d}$ are bounded by $(p-1)d+m$. Fix any integral lift of the matrix given by (16), denoted by $M_d$. Specialize $A,B$ to the Teichmüller lifts of $a,b$ in the unramified extension with residue field $\mathbb F_q$. These are the unique lifts fixed by the $q$-th power map, by simple-root lifting. Let a subscript in parentheses mean that the parameters are raised to their $p^j$-th powers.

In the above numerator bases, a full cycle is $\mathcal C_q$ applied after multiplication by

$$
                 R(X)=\prod_{j=0}^{h-1} R_{d,d,(j)}(X^{p^j}).
$$

The product has absolute exponents at most $(q-1)(d+1/2)$. Its trace contribution is

$$
 \operatorname{Tr}(M_{d,(h-1)}\cdots M_{d,(0)})
     \equiv \sum_{i=-d}^{d}[X^{(q-1)i}]R
     =\frac{1}{q-1}\sum_{\xi^{q-1}=1}R(\xi)\pmod{p^{L_d}}.          \tag{17}
$$

The roots on the right are the nonzero Teichmüller representatives. If $g(\xi)$ is a unit, the ratios $G^d/g^d$ telescope around the cycle. The remaining product of the $u$ factors has square one and reduction $g(\xi)^{(q-1)/2}$, so it agrees with the quadratic character to full precision. If $g(\xi)$ is a nonunit, the corresponding $G$ at that step is divisible by $p$. Every term in (16) with $i=d$ then has valuation at least $d-l_d$. Thus this point contributes zero. By (12) the cycle trace is $t(E)/(1-q)$ modulo $p^{L_d}$.

### 8.2 Reducing to two dimensions without losing the trace

Write $\delta=A^2-4B$, $\theta=X\,d/dX$, $z=1/g$, $w=\theta g/g$, and $\mathcal D=\theta-w/2$. Then $w^2=P(z)=1-2Az+\delta z^2$. A basis of $V_d$ consists of $1$ at level zero and $z^i,wz^{i-1}$ at level $i$ for $1\le i\le d$. Indeed the two new numerators at each stage can first be taken to be $1,X$, since the quotient by $X^2+AX+B$ has that basis and $B$ is invertible. Now use $w=(2X+A)z-1$ and invertibility of 2.

On an input $X^a/g^i$ with $|a|\le i$, the $j$-th summand of (16), after applying $\mathcal C_p$ and dividing by $(g')^d$, lies in $p^j V'_{l_i+j}$. After extracting the $G$ power, the bound on the remaining absolute numerator exponents is $\lfloor(i+m+pl_i-i+pj)/p\rfloor=l_i+j$. We can therefore use lifts of the step for which every entry from level $i$ to level $k$ has valuation at least $\max(0,k-l_i)$.

Over characteristic zero with $\delta$ inverted, direct differentiation gives

$$
\begin{aligned}
 \mathcal D z^j&=-(j+1/2)wz^j,\\
 -2\mathcal D(wz^j)&=(2j+1)z^j-4(j+1)Az^{j+1}+(2j+3)\delta z^{j+2}.
\end{aligned}                                                       \tag{18}
$$

Here $\theta z=-wz$ and $\theta w=-zP'(z)/2$ with $P'$ the ordinary polynomial derivative. Elimination by highest level in (18) gives

$$
             V_d=\langle1,z\rangle\oplus\mathcal D V_{d-1}.
$$

Write $T_d$ for the matrix of the new basis in the old one, using the original level basis for $V_{d-1}$. On an input of level $k$, the $p$-adic denominator loss of $T_d^{-1}$ is at most

$$
                 b_k=v_p\!\left(\prod_{i=1}^k(2i-1)\right).
$$

For the terms with $w$ only one odd divisor is needed. In eliminating $z^k$, each path uses each odd divisor at most once and at most $k$ factors of $\delta^{-1}$. We have $b_0=0$, $b_k\le k-1$ for $k\ge1$ by the factorial bound $v_p((2k-1)!)\le (2k-1)/(p-1)$, and $b_k\le k/(p-1)+\log_p(2k)$ by counting odd multiples of the successive powers of $p$.

The derivative is chosen so that

$$
         \mathcal M\mathcal D=p\mathcal D'\mathcal M .               \tag{19}
$$

In fact, $\theta u/u=(p\,w'(X^p)-w)/2$ and $\mathcal C_p\theta=p\theta\mathcal C_p$. These identities follow by differentiation in the localization and are valid at each finite precision. Before the change of basis we thus have $M_d\mathcal D\equiv p\mathcal D'M_{d-1}\pmod{p^{L_{d-1}}}$. Clearing denominators with powers of $g'$ does not lose precision since its leading Laurent coefficient is one.

Take $d=100(H+1)$. Then $L_{d-1}-b_d\ge H$, using $L_{d-1}\ge 2(d-1)/3-1/2$. Equation (19) gives the right columns of the following block matrix.

$$
         (T'_d)^{-1}M_d T_d\equiv
              \begin{pmatrix}J&0\\ U&p M_{d-1}\end{pmatrix}
                         \pmod{p^H}.                              \tag{20}
$$

For the two left columns use $l_0=l_1=0$. The terms arriving at level $k$ are already divisible by $p^k$, which pays for all $b_k$ digits. Thus the entire matrix is integral at $p$ for smooth parameters, and the second row of the two by two block $J$ is divisible by $p$. In constructing it symbolically the parameter denominator can be taken to be a power of $A^{2p}-4B^p$ of exponent $O(H)$, allowing Laurent powers of $B$. After clearing this denominator the exponents of $A$ are nonnegative and all absolute degrees are $O(pH)$.

For the degree assertion, reduce numerator monomials by $X^2=gX-AX-B$ and $X^{-1}=B^{-1}(g-X-A)$, or use the corresponding two-term recursions for higher positive and negative powers. Each step reduces the remaining absolute exponent, up to the final choice $1,X$. The next-step parameters have degrees $p$. There are $O(d)$ steps of reduction on each path, followed by $O(d)$ steps of (18). Only constantly many indeterminates occur. Formula (16) and these recursions therefore use polynomially many bit operations in $p,H$ by retaining $H+b_d$ digits before exact divisions. For the right columns of (20), the congruence precision before division is sufficient even with $d-1$ in place of $d$.

Make the changes of basis in characteristic zero around the full cycle, which returns to the original basis. Since both diagonal blocks in (20) are integral we may take the trace modulo $p^H$. By (17) at the two adjacent cutoffs, the full trace is $t/(1-q)$ and the lower diagonal block contributes $q\,t/(1-q)$. Subtraction gives

$$
                \operatorname{Tr}(J_{(h-1)}\cdots J_{(0)})
                              \equiv t(E)\pmod{p^H}.               \tag{21}
$$

In particular, when $h<H$ simply discarding the lower block before accounting for its trace would change the result.

### 8.3 Taking the moment and summing the parameters

We describe three operations needed to turn (21) into (15).

**Reduce the exponent.** For an integer $t$ and $r\ge H$, write $r=i+(p-1)v$ with $H\le i<H+p-1$. Then

$$
               t^r\equiv t^i\sum_{j=0}^{H-1}\binom vj
                                  (t^{p-1}-1)^j\pmod{p^H}.
$$

This is the binomial expansion for units, and both sides vanish for nonunits. All binomial coefficients needed here take polynomial time in $H,\log(2+r)$ by integer arithmetic. We now need only exponents $k\le p(H+1)$, including $r$ itself when $r<H$.

**Take symmetric powers.** Put $C=J_{(h-1)}\cdots J_{(0)}$ and $s_j=\operatorname{Tr}(\operatorname{Sym}^j C)$, with $s_{-1}=0$. The identity $\sum_{j\ge0}s_j Z^j=\det(I-ZC)^{-1}$ gives

$$
            (\operatorname{Tr}C)s_j=s_{j+1}+(\det C)s_{j-1}.
$$

This is a polynomial identity, valid over the coefficient rings in use. Repeated application starting at $s_0=1$ expresses $(\operatorname{Tr}C)^k$ as an integral combination of $(\det C)^j s_{k-2j}$. Each term uses local matrices $(\det J)^j\operatorname{Sym}^{k-2j}J$ of order at most $k+1$, obtained by ordinary binary form substitution. The recurrence requires no knowledge of the determinant of the full cycle.

**Clear the denominators and sum.** Use a common denominator $(A^{2p}-4B^p)^R$ per step with $R=O(kH)$. Write $Y$ for the product of the bases $A^{2p}-4B^p$ around the orbit. Modulo $p$ it is the field norm of $a^2-4b$. Choose $H\le c<H+p-1$ such that $R+c=(p-1)l$. Multiply the cycle of numerator matrices by

$$
             Y^c\sum_{j=0}^{H-1}\binom{-l}{j}(Y^{p-1}-1)^j .        \tag{22}
$$

At a nonsingular parameter this equals $Y^{-R}$ modulo $p^H$. At $a^2=4b$ it is zero by the factor $Y^c$, so the numerator may be evaluated there without inverting the discriminant. Expansion gives polynomially many powers of $Y$, each a product of local weights.

First take both parameters nonzero. For one parameter let the exponents at successive steps be $m_0,\ldots,m_{h-1}$, each of absolute value at most $U=\operatorname{poly}(p,H)$. Summing over all nonzero lifts contributes $q-1$ if $q-1\mid\sum_i p^i m_i$, and zero otherwise. This divisibility is equivalent to the existence of a unique cycle of integer carries

$$
         m_i+c_i=p c_{i+1},\qquad c_h=c_0,\qquad
                                  |c_i|\le U/(p-1).                \tag{23}
$$

Necessity and uniqueness follow by taking $c_0=(\sum_i p^i m_i)/(q-1)$ and the corresponding cyclic rotations. Conversely the equations telescope. Use one carry for each parameter. Enlarge each local matrix by the two carry indices, placing the coefficient of a Laurent monomial in the entry given by (23) for its incoming and outgoing carries. Take the trace of the product and multiply by $(q-1)^2$. For $a=0$ substitute zero first, use just the carry for $B$, and multiply by $q-1$.

This computes (15) using matrices of polynomial order over $\mathbb Z/p^H$. In particular no list of the $p^h$ field elements is needed. The unramified extension was used to prove the identities. All symbolic coefficients and the final carries are defined over the base ring. This proves Theorem 7. $\square$

For exact integer moments one can choose $p^H>2q^2(2\sqrt q)^r$ and take the centered representative. This additional precision depends on the numerical order $r$. For the modular assertion of Theorem 7 the dependence on the order remains logarithmic.

## 9. Sixteen matrices and the odd multiplication table

We give a second model with positive weights on every proper divisor. Here the individual objects are words and each position has a fixed alphabet. This permits a geometric analysis of the whole indicator tensor.

Let $\mathbf i,\mathbf j,\mathbf k$ be the quaternion units. Write $|w|^2=w\bar w$ and use the ordinary real part. For

$$
             \mathcal A=\{1+s\mathbf i+t\mathbf j:s,t=\pm1\}
$$

define sixteen integral four by four matrices by the real-linear actions $M_{uv}(z)=uz\bar v$ for $u,v\in\mathcal A$. Each satisfies $M_{uv}^{\mathsf T}M_{uv}=9I$. For a positive odd integer $h$ set $q=3^h$.

**Theorem 8.** The set of absolute traces of words of length $h$, divided by four, is exactly

$$
 \left\{\frac14\left|\operatorname{Tr}\prod_{i=1}^{h}M_{u_i v_i}\right|
             : u_i,v_i\in\mathcal A \right\}
       =\{ab:1\le a,b<\sqrt q,\quad a,b\text{ odd}\}.              \tag{24}
$$

**Proof.** Set $P=1+\mathbf i+\mathbf j$, so $P^2\equiv1\bmod2$ and all four letters are congruent to $P$ modulo 2. Every integral quaternion $w$ of squared length $3^h$ congruent to $P^h$ modulo 2 is a word up to an overall sign. We prove this assertion for all nonnegative lengths. At length zero the possibilities are $\pm1$. If all coordinates are divisible by 3, apply induction to $w/3$ and append $u\bar u=3$ for a letter $u$. Otherwise $w\bmod3$ has exactly three nonzero coordinates. For $w=(a,b,c,d)$ the condition $w\bar u=0\bmod3$ is precisely

$$
                     b=sa-td,\qquad c=ta+sd\pmod3 .
$$

The four planes given by these equations meet pairwise only at zero, since the sum of two squares in $\mathbb F_3$ vanishes only at zero. Their 32 nonzero elements account for all vectors of norm zero other than zero. Divide $w\bar u$ by 3 and repeat. Its norm is $3^{h-1}$, its parity is as required, and it cannot be divisible by 3 because multiplying it by $u$ recovers $w$. In this primitive case the word and sign are unique.

For odd $h$, the real part of a word is odd and has absolute value less than $\sqrt q$. Conversely, for each odd $a$ in this range, $q-a^2\equiv2\bmod8$. The [three-square theorem](https://arxiv.org/pdf/1204.0134#page=2) gives $q-a^2=b^2+c^2+d^2$. Exactly two coordinates on the right are odd. Place them at $b,c$ and apply the preceding argument. When $3\nmid a$, primitivity shows that the number of words with absolute real part $a$ is exactly $r_3(q-a^2)/3$, where $r_3$ counts ordered signed representations. The even coordinate occurs equally often at the three positions. For each representation with even final coordinate the overall sign is fixed by demanding positive real part.

Finally $\operatorname{Tr}(z\mapsto xz\bar y)=4\Re(x)\Re(y)$ by checking the quaternion basis and using bilinearity. In composition the two rows of letters multiply independently in the same order. This proves (24). $\square$

For the rest of Sections 9–11 let $N$ be composite and coprime to 6, and choose the largest **odd** $h$ with $3^h<N^2$. Thus $N/3<\sqrt q<N$, so the ordered absolute real parts of the two rows at absolute trace $4N$ run through precisely the ordered proper factor pairs of $N$. Indeed, both factors of every such pair are at most $N/5$, and neither row can give $N$. A word at this trace gives a proper divisor by taking the absolute real part of the product of either row. A procedure for testing whether a given prefix has a completion would recover a word by at most $16h$ calls. Alternatively, in Theorem 6 we may take as $w_a$ the number of such words of first absolute real part $a$. These weights are positive, with total at most $16^h<N^6$.

Define the tensor $T_N$ with $h$ indices, each ranging over the sixteen letters, whose entries indicate absolute trace $4N$. Write $\mathcal W=\operatorname{supp}T_N$ and $M_0=|\mathcal W|$. In either row, adjacent conjugate letters would give a real part divisible by 3. The same holds across the boundary of the word by cyclicity of the real part. Every block of $k\ge1$ positions in a hit therefore has at most $(4\cdot3^{k-1})^2<2\cdot9^k$ possible values.

### 9.1 Pairs of points on a sphere

For a proper divisor $a$, put $R=q-a^2$. Since $a\le N/5$, we have $R\asymp q$, $R\equiv2\bmod8$ and $3\nmid R$. We use two classical estimates, including their dependence on a common divisor.

* $r_3(R)=R^{1/2+o(1)}$ in this residue class, with ineffective lower constants. See [Bourgain, Sarnak and Rudnick, page 2](https://arxiv.org/pdf/1204.0134#page=2).
* For $|t|<R$, the number of ordered pairs $x,y\in\mathbb Z^3$ with $|x|^2=|y|^2=R$ and $x\cdot y=t$ is at most $R^{o(1)}\gcd(R,t)^{1/2}$. See [Lester and Rudnick, Lemma 5.1](https://arxiv.org/pdf/1508.01074#page=15), citing Pall.

For a single row with absolute real part $a$, let $d_a(v)$ be the number of completions of a length-$k$ prefix $v$. Rotate any cyclic interval to the beginning. Write the two quaternion products in a pair of completions, after sign choices, as $(a,x)$ and $(a,y)$. Left multiplication by the common prefix multiplies inner products by $3^k$. Consequently

$$
          a^2+x\cdot y\equiv0\pmod{3^k},\qquad
          x\cdot y=R-j3^k,\qquad 0\le j\le 2R/3^k .
$$

By uniqueness of the row the pair of points determines the pair of words. The endpoints contribute at most $2r_3(R)$. At the other values the gcd in the second estimate is $\gcd(R,j)$. Since

$$
   \sum_{1\le j\le 2R/3^k}\gcd(R,j)^{1/2}
          \le \frac{2R}{3^k}\sum_{l\mid R} l^{-1/2}
          \le \frac{2R}{3^k}\tau(R),
$$

the resulting bound is

$$
             \sum_v d_a(v)^2\le N^{o(1)}(\sqrt q+q/3^k).           \tag{25}
$$

Here and below $\tau(m)=m^{o(1)}$ follows by bounding $j+1\le p^{\epsilon j}$ at all sufficiently large primes $p$, and absorbing the finitely many smaller primes into a power of $\log m$.

For a cyclic interval $I$ in the paired alphabet write $d_I(v)$ for its completion count. The supports for distinct ordered factor pairs are disjoint. For each pair there are $qN^{o(1)}$ words by the first classical estimate. Applying Cauchy–Schwarz over at most $\tau(N)$ pairs before using (25) separately in the two rows gives

$$
 \begin{aligned}
      M_0&=qN^{o(1)},\\
      \sum_v d_I(v)^2&\le M_0 N^{o(1)}
                       \max(1,q/9^{|I|}).
 \end{aligned}                                                      \tag{26}
$$

The estimates hold uniformly in the interval. Equality with a factor $N^{o(1)}$ allows errors of either sign in the logarithm.

## 10. Rank when two kinds of error are allowed

A flattening has the letters of one interval as its row index and the remaining letters as its column index. We allow a real error measured in Frobenius norm and an arbitrary entrywise multiple of an integer modulus. The integer matrix of multiples need not have low rank or small entries. We first give a version of the [minor argument of *Arithmetic tensor geometry*, Section 2](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L432-L519) that stays positive up to relative error one for modulus two.

**Lemma 9 (identity matrix).** Suppose $I_r=Z+G+E$ over the reals with $bZ$ integral and $G$ a matrix of multiples of $m$, for integers $b\ge1$, $m\ge2$. Put $s=\operatorname{rank}(Z+G)$, $R=\operatorname{rank}Z$, and $D=r-\|E\|_F^2$. If $D>0$, then $s\ge D$ and

$$
 R\ln(mb)\ \ge\
 s\ln\frac{m}{1+\sqrt{1-D/s}}
 \ \ge\ s\ln(m/2)+D/4.                                            \tag{27}
$$

**Proof.** Write $B=Z+G$ and let $P$ be orthogonal projection onto the orthogonal complement of its kernel. Since $E$ acts as the identity on that kernel,

$$
 \|EP\|_F^2=\|E\|_F^2-(r-s)=s-D,\qquad
 \|B\|_F=\|P-EP\|_F\le\sqrt s+\sqrt{s-D}.
$$

This subtraction is useful when much of the error is already forced by a large kernel. Suppose $R\le s$. In a nonzero $s$-rowed minor of $B$ expand by multilinearity in the rows. Terms using $j>R$ rows of $Z$ vanish. Every other term is an integral multiple of $m^{s-j}/b^j$, hence of $m^{s-R}/b^R$. The sum of the terms has absolute value at least $m^{s-R}/b^R$. By Hadamard's inequality and the arithmetic–geometric mean inequality this absolute value is at most $(\|B\|_F/\sqrt s)^s$. This gives the first bound, which also holds directly for $R>s$. For the second use $\sqrt{1-t}\le1-t/2$ and $-\ln(1-t/4)\ge t/4$. No coprimality of $m,b$ was used. $\square$

### 10.1 Extracting a diagonal with small error

Let $W$ be any zero-one matrix with $M_0>0$ ones, row degrees $r_i$ and column degrees $c_j$. Write

$$
             A=M_0^{-1}\sum_i r_i^2,\qquad B=M_0^{-1}\sum_j c_j^2.
$$

Suppose $\|E\|_F^2\le(1-\eta)M_0$ with $0<\eta\le1$. We claim that there is an identity submatrix of $W$, after ordering its columns, such that on the same block

$$
          r-\|E_{\rm block}\|_F^2
                  \ \ge\ \frac{\eta^4 M_0}{2048 AB},                \tag{28}
$$

where $r$ is the block order. The claim accounts for errors on the off-diagonal zeros.

Regard ones as edges. Delete rows of degree above $U=8A/\eta$ and columns of degree above $V=8B/\eta$. This discards at most $\eta M_0/4$ edges by the two second moments. Sample each remaining edge independently with probability $\rho=\eta/(16UV)$. Discard a sampled edge if any other sampled edge shares an endpoint with it or if either cross entry is a one. Each edge has at most $2UV$ conflicts by summing degrees at the neighbors of its two endpoints.

The survivors give an identity block of expected order at least $\rho M_0(1-\eta/4-2\rho UV)$. A one can enter the block only by being sampled. A zero needs two distinct sampled edges at its endpoints, an event of probability at most $\rho^2 UV$. The expected squared error on the block is therefore at most $(\rho+\rho^2 UV)(1-\eta)M_0$. Subtracting gives at least $\rho\eta M_0/2$, proving (28).

### 10.2 Every contiguous cut

**Theorem 10.** Let $W$ be a flattening of $T_N$ on a cyclic interval of length $1\le k\le h/2$. Uniformly over the cuts and over fields, its ordinary rank satisfies

$$
                     9^k N^{-o(1)}\le\operatorname{rank}W\le 2\cdot9^k.
                                                                    \tag{29}
$$

The same bounds hold after replacing the ones by arbitrary nonzero field elements. For the zero-one matrix itself, if $W=Z+G+E$ as in Lemma 9 with $\|E\|_F^2\le(1-\eta)M_0$, then

$$
            \operatorname{rank}_{\mathbb R} Z
                  \ \ge\ \frac{\eta^4}{\ln(mb)}\,9^k N^{-o(1)}.       \tag{30}
$$

**Proof.** The row bound follows from the alphabet count after (24). By (26), $A\le N^{o(1)}q/9^k$ and $B\le N^{o(1)}$, since the complement has length at least $h/2$. Apply (28) with zero error and $\eta=1$ to obtain a diagonal with nonzero entries in every field. For the real and modular assertion, use (28) with the given error and apply (27) to the resulting block. Rank cannot increase on restriction. $\square$

For the balanced cut the exact rank is $N^{2+o(1)}$. A representation that factors this matrix through a vector space needs at least that dimension in the exact case. The proof uses the support of the complete set of hits. It imposes no analogous requirement on a procedure that finds just one word.

## 11. A planar spectral calculation

We now use the placement formalism of *Arithmetic tensor geometry*. It assigns a value to a tensor whose indices have specified locations. The point of changing the placement is that a single cut sees only two groups of positions, while a planar arrangement can impose simultaneous constraints from a continuum of projections.

We state the inputs from the preprint explicitly. Fix a field and a functional $H(T;x)$ on nonzero tensors at finite placements in a Euclidean space, with indices at a common point grouped together. Use base-two logarithms and entropy in this section. The following are the ordinary spectral properties used here, from the [spectral-space discussion](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L633-L763) and [Appendix A](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L7066-L7355).

* Local linear maps cannot increase the value. Tensor products add values. Inserting trivial factors has no effect, and at a single point the value is zero.
* Moving indices of dimensions $q_i$ from $x_i$ to $y_i$ changes the value by at most $\sum_i\|x_i-y_i\|\log_2 q_i$. The value is jointly convex in the placement.
* Write $\delta(A)=\sqrt{2\pi}\,\mathbb E_g\max_{a\in A}\langle g,a\rangle$ for standard Gaussian $g$. The diagonal tensor sharing one of $r$ labels among the points of $A$ has value $\delta(A)\log_2 r$. If the label is already readable at every point of $A$, copying it also to $B$ increases the value by at most $(\delta(A\cup B)-\delta(A))\log_2 r$.

We use the last rule only for a function of a basis index. A local map copies that function into a fresh register while keeping the original index. Our conclusions about $H$ are conditional on these properties. The ordinary and modular matrix estimates in Section 10 make no such assumptions.

### 11.1 Mutual information for a general support

Let $C$ be the support of $T$ in a product basis on $J=\{1,\ldots,m\}$. The nonzero coefficients can be arbitrary. For strictly positive weights $w_j$ on each coordinate alphabet, draw $X$ on $C$ from

$$
                 \mu(c)=Z^{-1}\prod_{j\in J}w_j(c_j).
$$

In particular all the weights can be one. Put $f(S)=\mathsf H(X_S)$, $f(\varnothing)=0$, and $S_t=\{j:\langle g,x_j\rangle>t\}$.

**Theorem 11.** Under the stated spectral properties,

$$
 H(T;x)\ \ge\ \frac{\sqrt{2\pi}}{2}\mathbb E_g
     \int_{\mathbb R} \mathsf I(X_{S_t};X_{J\setminus S_t})\,dt,    \tag{31}
$$

where the integrand is $f(S_t)+f(J\setminus S_t)-f(J)$.

The restriction on the distribution matters. An arbitrary distribution on the support of an all-ones matrix could concentrate on the diagonal even though the matrix has rank one. The proof below extends the projection-order construction for subgroup codes in Appendix A of the preprint. The extra step is to obtain unique decoding among all terms retained by local maps.

**Proof, local restriction and labels.** Take $l$ tensor copies and group the strings at each coordinate. Fix $\epsilon>0$. Keep a string at coordinate $j$ exactly when its average $\log_2 w_j$ differs from $\mathbb E_\mu\log_2 w_j(X_j)$ by at most $\epsilon$. These are local projections. Denote the resulting tensor by $T_l$ and its support by $C_l$. The probability of $C_l$ under $\mu^l$ tends to one. Each retained tuple has probability between $2^{-l(f(J)+m\epsilon)}$ and $2^{-l(f(J)-m\epsilon)}$. In particular $\log_2|C_l|\le l(f(J)+m\epsilon)$.

For the analysis take $D_l\subseteq C_l$ on which every marginal log probability per copy differs from $-f(S)$ by at most $\epsilon$. Its probability also tends to one by the law of large numbers for finitely many subsets. For $c\in D_l$ the number of elements of the full $C_l$ agreeing with $c$ on $S$ is at most

$$
                 2^{l(f(J)-f(S)+(m+1)\epsilon)}.                    \tag{32}
$$

Indeed, divide the marginal probability by the minimum retained probability. There is no requirement that a local map recognize $D_l$.

For a permutation of the coordinates let $B_j$ be the predecessors of $j$ and put $a_j=f(B_j\cup\{j\})-f(B_j)$. Assign each possible coordinate string independently and uniformly to a binary label of length $\lceil l(a_j+(m+2)\epsilon)\rceil$, independently across coordinates. For another tuple differing precisely on a nonempty $U$, the probability of a collision in all labels is at most $2^{-l\sum_{j\in U}(a_j+(m+2)\epsilon)}$. The chain rule and conditioning on all coordinates outside $U$ give

$$
                \sum_{j\in U}a_j\ge f(J)-f(J\setminus U).
$$

Using (32) on $J\setminus U$ and summing over $U$, the failure probability for $c$ is at most $2^m2^{-l\epsilon}$. For any fixed finite list of permutations choose label functions for each of them. Averaging the failed probability mass shows that there are choices for which the set $D'_l\subseteq D_l$ of tuples decoded uniquely in **all** these orders has probability tending to one. Thus

$$
                  \log_2 |D'_l|\ge l(f(J)-m\epsilon)+o(l).
$$

At a site receiving all labels of one order, a linear map on their joint basis can discard everything except combinations coming from $D'_l$ and decode those combinations. Their uniqueness holds among the full $C_l$, including its atypical terms.

### 11.2 Collecting labels at the vertices

Choose a centrally symmetric polytope $Z$ with vertices $V$. Take a Minkowski sum of segments $[-u,u]$ for all nonzero differences $u=x_i-x_j$ and all coordinate directions. Scale it so its support function $h_Z(g)$ exceeds $\max_j|\langle g,x_j\rangle|$ for every $g\ne0$. On the open cone $\Gamma_v$ of directions exposing the single vertex $v$, the decreasing order of the projections of the $x_j$ is fixed. Coincident points use a fixed tie rule. Use these finitely many orders in Section 11.1.

For $K>0$ make basis copies of each coordinate string of $T_l$ at all sites $x_j+KV$. The resulting tensor $U_l$ satisfies

$$
                  H(U_l)\le lH(T;x)+K\delta(Z)\log_2 |C_l|.         \tag{33}
$$

To see this, for any fixed tensor with placement vectors $x,y$ use joint convexity on $x+y=(1-1/a)ax/(a-1)+(1/a)ay$, then let $a\to\infty$. The movement bound gives continuity at $x$. With just the original placement, all copies of each string coincide and can be made locally. With just the scaled displacements, each vertex reads the whole tuple, giving a diagonal of size $|C_l|$. Its nonzero coefficients can be absorbed at one vertex. Dividing by $a$ gives the second term in (33).

For each $v,j$ copy the corresponding label to $(K+1)v$ at cost per bit at most

$$
          D_{v,K}(x_j)=\delta((x_j+KV)\cup\{(K+1)v\})-K\delta(Z).
$$

Decode at the new vertices and erase the old registers by mapping each basis element to the scalar one. Only tuples in $D'_l$ remain, with nonzero coefficients, giving a diagonal. Hence, with $a_j^v$ the increments for the order at $v$,

$$
 \begin{aligned}
 (K+1)\delta(Z)\log_2 |D'_l|
   &\le lH(T;x)+K\delta(Z)\log_2 |C_l|\\
   &\quad+\sum_{v,j}\lceil l(a_j^v+(m+2)\epsilon)\rceil D_{v,K}(x_j).
 \end{aligned}                                                       \tag{34}
$$

Divide by $l$, send $l$ to infinity, then send $\epsilon$ to zero at fixed $K$. As $K\to\infty$,

$$
  D_{v,K}(x_j)\longrightarrow\sqrt{2\pi}\,\mathbb E_g
          \mathbf 1_{\Gamma_v}(g)(h_Z(g)-\langle g,x_j\rangle).
$$

Indeed, inside the positive part defining the width difference the term $K(\langle g,v\rangle-h_Z(g))$ tends to minus infinity off the closed cone. The boundary has measure zero, and a constant times $\|g\|$ dominates the positive part. Since $\sum_j a_j^v=f(J)$, the widths cancel in (34), leaving

$$
              H(T;x)\ge\sqrt{2\pi}\,\mathbb E_g\sum_j
                                    a_j(g)\langle g,x_j\rangle .
$$

For decreasing projections $z_1,\ldots,z_m$ the sum is $z_m f(J)+\sum_{i<m}(z_i-z_{i+1})f(\{1,\ldots,i\})$ in that order. Averaging the expressions for $g$ and $-g$ introduces the complementary sets and subtracts $f(J)$ on each gap. This proves (31). $\square$

### 11.3 The circle

**Corollary 12.** Place the $h$ positions of the word tensor in order on the unit circle as a regular polygon. For every ordinary planar functional satisfying the properties above, even after arbitrary nonzero reweighting of the support,

$$
              H(T_N;x)=h\log_2 9+o(h)=4\log_2 N+o(\log N).          \tag{35}
$$

**Proof.** Draw a hit uniformly. By (26) and the entropy bound by collision probability, for each interval $I$ of length $k$,

$$
 \mathsf H(X_I)\ge-\log_2\sum_v(d_I(v)/M_0)^2
                   \ge \min(k,h/2)\log_2 9-o(h).
$$

The size of the alphabet of admissible blocks and the total support bound give the corresponding upper estimate within $o(h)$. Every half-plane selects a cyclic interval, so the mutual information is $\min(k,h-k)\log_2 9+o(h)$ uniformly. The integrated error is $o(h)$ because the range of nontrivial thresholds is at most $2\|g\|$.

Join each site to the site $(h-1)/2$ steps ahead. The resulting $h$ distinct chords have length $2\cos(\pi/(2h))$. A smaller arc of $k$ sites contains no complete chord and has two incident chord ends per site. Exactly $2k$ chords cross. For any pair of sites the integral in (31) with the crossing indicator in place of mutual information equals their Euclidean distance, since the expected absolute Gaussian projection is $\sqrt{2/\pi}$ times that distance. Half the sum of chord lengths therefore gives the lower bound $h\cos(\pi/(2h))\log_2 9-o(h)$.

![Nine sites on the unit circle with eight chords crossing a cut of four sites, and the crossing count for all arc sizes](figures/chords.png)

*Figure 2. The crossing identity at $h=9$. The short side of the cut contains sites 0 through 3. Blue chords cross the cut. The single grey chord has both ends on the other side.*

For the upper estimate gather consecutive groups of $\lceil\sqrt h\rceil$ indices at their first sites, allowing a shorter last group. The total movement cost is $O(\sqrt h)$, since each original dimension is 16 and each distance is $O(1/\sqrt h)$. Compress each group locally to its admissible basis of size at most $2\cdot9^k$ for group length $k$. This is reversible on the tensor. Moving the groups to the center costs at most $h\log_2 9+O(\sqrt h)$. At the center the value vanishes. This proves (35). $\square$

The lower bound recovers the leading cost of gathering the compressed blocks. It uses only projections of the support and the listed spectral properties. In particular (35) is a statement about the ordinary functional. Extending it to perturbations would require justifying the label and decoding operations with those perturbations.

## 12. Finite checks and remaining questions

The following computations use exact integers or finite rings. We give the input ranges and counting rules so that the checks can be repeated independently. In particular the counts in Section 12.1 were obtained by enumeration. They do not time a fast representation test.

### 12.1 One-bit decoding

For every $5\le N<3000$ with $\gcd(N,6)=1$, and each $D$, loop through $1\le v<N$. Retain $v$ exactly when $N^2+Dv^2$ is a square with square root exceeding $a_Dv$. Check (3) against trial factorization, test coverage of every split prime by the quotients $N/\gcd(v,N)$, and check Section 2.3 for every unordered pair. This gives 999 inputs, 2,997 point sets, 2,874 points and 2,506 pairs. All tests passed.

The full subdivision and reconstruction check used

$$
             N\in\{35,77,115,119,143,385,517,799,1001,2695\}
$$

without trial division of the input. Use every prime $5\le\ell\le97$ not dividing $N$. This is a shorter list than the worst-case prescription. We checked the attained maximum against the independent enumeration and the CRT size inequality for each case. For each finite slope form the fan of Section 4, test its internal rays separately and count positive solutions on each primitive open sector. To count on a sector, loop through $Y\ge1$ with $CY^2<N^2$ and test whether

$$
       \sqrt{B^2Y^2+4A(N^2-CY^2)}-BY
$$

is a positive integer multiple of $2A$. Count each sector occurrence, including repeated forms. Compare the sum on each slope with the direct list above.

| Quantity | Count |
|---|---:|
| Finite slope classes examined | 30,735 |
| Hits on internal rays, counted over primes | 624 |
| Sectors skipped by the content test | 20,308 |
| Primitive sector calls | 1,227,254 |
| Zero representations | 1,227,028 |
| Exactly one representation | 222 |
| More than one representation | 4 |

The decoder received just the slope bits. We tried parity, existence, the exact-one indicator, and a rule returning one on multiple solutions exactly when $3\mid A$. All 120 combinations of input, form and rule recovered the correct coordinates. We also let the four ambiguous calls vary independently and checked all 16 completions. As examples, the lists of distinct quotients before primality testing for 1001 and 2695 were respectively $\{7,11,13,143\}$ and $\{5,7,11,49\}$. The extra composite quotients illustrate the need for the final primality test.

### 12.2 The positive definite variant

Use $N=77,143,169,221,289,391,437,667,1147,1859$. For each input take all primes $D\equiv1\bmod4$ through 53 coprime to $N$, every positive $H$ with $3H^2\le4D$ and $\gcd(H,N)=1$, and all primes $5\le\ell\le311$ coprime to $DHN$. For each admissible $t$ in (8) with $\ell\nmid t^2+D$, loop over $1\le Y\le \sqrt{HN^2/D}$. Test both signs of the square root of $HN^2-DY^2$ for congruence to $tY$ modulo $H\ell$, counting a zero root only once. This can be batched by caching the square roots before looping over $t$. Each hit with positive $Y$ contributes two to the full coefficient. Return its half modulo two, then combine the bits by slope.

Of 2,699,338 calls, 12,248 had a single opposite pair and 174 had several pairs. All 336 reconstructions agreed with an independent enumeration looping on $x$ in (9), imposing just the first three conditions. They gave 216 points with 108 repetitions of second coordinates beyond the first occurrences. In the root bisection retain the full variation difference at each singleton. For every input the recovered quotients included every $p^e$ with $p^e\parallel N$.

The finite bound 53 was chosen after testing 41. For $N=221=13\cdot17$ the shorter list missed 17. The eligible primes through 41 are $5,29,37,41$ and all four values of $-D$ are nonsquares modulo 17. In contrast, $-53\equiv-2$ is a square there. Thus the successful list has no significance as a uniform field bound.

### 12.3 Traces over finite fields

For each row of the following table use both $q=p$ and $q=p^2$. Over the quadratic extension take a square root of the least positive quadratic nonresidue as the second basis element. Enumerate every parameter pair $a,b$ with $b(a^2-4b)\ne0$. The number of pairs is $(q-1)^2$. Count points directly by tabulating the number of preimages of each element under squaring, including the single preimage of zero. Evaluate the two-dimensional cycle in Section 8 using lifts obtained by raising arbitrary integral representatives to $q^H$ modulo $p^H$. Check that the trace equals $q+1$ minus the number of projective points, and that the determinant equals $q$, both modulo $p^H$.

| $p$ | Precisions $H$ | Pairs over the prime field per precision | Pairs over its quadratic extension per precision |
|---|---|---:|---:|
| 3 | 1, 2, 3, 4, 5 | 4 | 64 |
| 5 | 3 | 16 | 576 |
| 7 | 3 | 36 | 2,304 |
| 11 | 2 | 100 | 14,400 |

All 17,772 comparisons passed. Separately, for $(p,H)=(3,1),(3,2),(3,3),(5,3)$ and both extension degrees, expand the symmetric powers through order four, sum the parameter monomials by cyclic carries, then convert to ordinary powers. Each of the 40 moment sums agreed with the sum from direct point counts. These checks include supersingular traces. The tests of unrestricted sums have no product condition on a second trace.

### 12.4 Words and ranks

At lengths $h=1,3,5,7,9$, multiply out the $4^h$ possible single rows and retain their absolute real parts. The numbers of distinct values were $1,3,8,23,70$. Forming the product sets gave $1,6,33,238,2019$ distinct values, agreeing with (24).

For the balanced cut we also built each row from the sphere representations in Section 9.1, checking the inner product congruence at every prefix length. To get a reproducible lower bound on rank, sort the edges by increasing product of the original endpoint degrees, breaking ties lexicographically by the entire word. Use the order $-1<1$ for signs, the pair $(s,t)$ for a single letter and the first row before the second at each position. Keep an edge if it shares no endpoint or cross one with earlier retained edges. The selected row and column sets were checked directly to induce an identity.

| $N$ | $h$ | Hits | Nonempty rows | Nonempty columns | Identity order found |
|---:|---:|---:|---:|---:|---:|
| 25 | 5 | 1,600 | 144 | 400 | 81 |
| 35 | 5 | 6,400 | 144 | 1,040 | 65 |
| 55 | 7 | 100,352 | 1,296 | 10,752 | 513 |
| 65 | 7 | 50,176 | 1,296 | 10,624 | 661 |
| 77 | 7 | 75,264 | 1,296 | 8,960 | 538 |
| 121 | 7 | 50,176 | 1,296 | 9,216 | 676 |

No optimality of these orders is intended. The sphere construction in this check used the divisors as known data.

### 12.5 Testing the moment decoder on both families

We also used the six inputs of the preceding table to connect Sections 6, 7 and 9. In the word model tabulate the absolute real parts of all single rows and combine pairs with product $N$. In the curve model use the largest power of three below $N^2$, allowing even exponents this time. Compute the histogram of $d(E)$ using (12). For efficiency, $(1,b)\mapsto(c,c^2 b)$ multiplies the trace by $\chi(c)$ by substituting $x\mapsto cx$ in the cubic. Thus each $b\ne0,1$ at $a=1$ supplies $(q-1)/2$ copies of each sign, counted twice at trace zero. Enumerate $a=0$ separately. Pair the histogram entries using (13) and check exact agreement with the integer product condition on every pair. Neither histogram construction needs the factors of $N$.

In each model form the consecutive moments of Theorem 6 with $B=2$, taking $C=8$ for curves and $C=6$ for words. Supply only $N$ and these moments to the positive semidefiniteness test.

| $N$ | Curve field size | Ordered curve hits | Moments per model | Prime recovered in both |
|---:|---:|---:|---:|---:|
| 25 | 243 | 2,928,200 | 12 | 5 |
| 35 | 729 | 2,861,913,600 | 14 | 5 |
| 55 | 2,187 | 14,985,677,056 | 14 | 5 |
| 65 | 2,187 | 7,492,838,528 | 16 | 5 |
| 77 | 2,187 | 11,239,257,792 | 16 | 7 |
| 121 | 6,561 | 550,830,080,000 | 16 | 11 |

The word hit counts agreed with the sphere enumeration. The very large curve multiplicities here are obtained by multiplying histogram counts. The time to enumerate the histograms themselves is exponential in the input bit length.

### 12.6 What would suffice next?

Theorem 1 leaves a precise algorithmic question. Given one of the specified forms and $N$, compute any legal bit at $N^2$ in $L_N[1/2,O(1)]$ time with polynomial dependence on the numerical coefficients. It suffices to handle the sectors constructed here, a subclass of the primitive forms of these discriminants. The positive definite version removes the quadrant restriction under GRH. Its small discriminants allow precomputation, but the requested coefficient can still have an exponentially large index in the input bit length.

For the elliptic family, the missing step is to impose the product test on two traces at low precision, or to obtain the short weighted moment list of Section 6 by another method. A lower bound for a pointwise polynomial filter need not persist after summation over a family. For the word tensor, prefix feasibility would suffice without constructing a tensor for all prefixes. The rank and placement arguments distinguish that task from retaining the complete set of witnesses. These are three separate open routes to a smoothness-free algorithm.

## Appendix A. What a small auxiliary polynomial would give

There is a different way to ask for a short description of witnesses. Suppose a polynomial is integer-valued and small on all short vectors with the correct hidden gcd labels. For the random lattices below its coefficients alone suffice to obtain a factor. We give the version with one vector on each side.

**Theorem A.1.** Fix an integer $C\ge1$. Let $N$ have bit length $n$, at least two distinct prime factors and no prime factor at most $n^{(10C+500)d}$, where

$$
             d=\left\lceil\sqrt{n/\log_2 n}\right\rceil,\qquad
             K=\lfloor\kappa\sqrt d\rfloor .
$$

Here $\kappa>0$ is sufficiently small depending on $C$, and $n$ is sufficiently large. In $n^{O_C(d)}$ bit operations a randomized construction, except with probability $o(1)$, gives surjections $a,b:\mathbb Z^d\to\mathbb Z/N$ and a known integral matrix $U$, or it may return a proper factor directly. On the same event the following holds simultaneously for all coprime factorizations $N=DE$ with $D\ge E>1$.

The target set consists of the pairs

$$
 \begin{aligned}
   \|x\|&\le n^{20}D^{1/d}, &\gcd(a(x),N)&=D,\\
   \|y\|&\le n^{20}E^{1/d}, &\gcd(b(y),N)&=E .
 \end{aligned}                                                       \tag{A1}
$$

It is nonempty. Suppose $P(x,y)$ is a nonconstant rational polynomial of total degree $1\le k\le K$ with integer values of absolute value at most $n^{Ck}$ everywhere on (A1) for just one such factorization. Compute the reduced denominators of the coefficients of

$$
             F(X,y)=k!P(UX,y),\qquad G(x,Y)=k!P(x,U^{\mathsf T}Y).
                                                                    \tag{A2}
$$

At least one of their gcds with $N$ is a proper factor. The test needs neither the factorization nor a sample from (A1). For explicit coefficients of total bit length $n^{O_C(d)}$ it takes $n^{O_C(d)}$ bit operations. Trial division through the assumed threshold is also within $L_N[1/2,O_C(1)]$.

### A.1 A direction over a composite ring

Sample $v$ uniformly from $(\mathbb Z/N)^d$. Write $H_0=n^{(C+100)K}$. With probability $1-o(1)$ its entries are units and for every $i>1$ the relation

$$
      \sum_{j=2}^d v_j f_j(v_i/v_1)=0\pmod N                       \tag{A3}
$$

is impossible unless all the integral polynomials $f_j$ vanish, when their degrees are at most $K$ and their coefficients have absolute value at most $H_0$.

To prove this, note that $\Omega(N)=O(d)$ by the prime size assumption, whence $\tau(N)\le2^{O(d)}$ and $N/\varphi(N)=1+o(1)$. The probability of any nonunit entry is $o(1)$. Condition on units. For fixed $i>1$, $z=v_i/v_1$ is uniform on the units and independent of $(v_j)_{j>1}$.

For a nonzero polynomial $f$ of the specified size the leading coefficient is a unit since $H_0$ is below every prime factor of $N$. If its degree is $1\le b\le K$, the proportion of roots modulo any $m\mid N$ is at most $b^{\omega(m)}m^{-1/b}$, with $\omega$ counting distinct primes. Indeed for $p^u\parallel m$ the roots modulo $p^u$ occupy at most $b$ classes modulo $p^{\lceil u/b\rceil}$. Otherwise interpolate at $b+1$ roots from different classes. Each Lagrange denominator has valuation at most $b(\lceil u/b\rceil-1)<u$, forcing the leading coefficient to be divisible by $p$. Multiply the proportions for the prime powers. Nonzero constants are units.

Consequently the probability that for some $i,f$ the gcd of $f(z)$ with $N$ is at least $\sqrt N$ is bounded by

$$
       2d(2H_0+1)^{K+1}\tau(N)K^{\omega(N)}N^{-1/(2K)}=o(1).
$$

The positive terms in its logarithm are $O_C(d\log n)=o(n/K)$. For each $i$ separately, condition now on a value of $z$ avoiding this event for that $i$. For any proposed nonzero list in (A3), expose all but one $v_j$, $j>1$, with $f_j\ne0$. The congruence permits at most $\sqrt N$ choices for it. A union bound over the lists and $i$ gives at most

$$
             2d(2H_0+1)^{(d-1)(K+1)}N^{-1/2}=o(1),
$$

since $dK^2\log_2 n\le(\kappa^2+o(1))n$ and $\kappa$ is sufficiently small. This establishes the assertion including repeated prime factors.

We use its following consequence. Suppose integral polynomials $Q_j(y)$ for $j>1$ have degree at most $K$ and coefficients bounded by $H_0$. If $\sum_{j>1}v_jQ_j(y)$ vanishes modulo $N$ on the kernel of $v^{\mathsf T}$, then all $Q_j$ are zero over the integers. After substituting

$$
                  y_1=-\sum_{i>1}(v_i/v_1)y_i
$$

we have a formal identity modulo $N$ by interpolation at $0,\ldots,K$ in each free variable, since the differences are units. Retain any nonempty subset $S$ of free variables and set the others to zero. We show that the restrictions of the $Q_j$ are zero **before** substitution. For $S=\{i\}$, each total degree gives exactly a relation (A3), with signs on alternate coefficients. For larger $S$, setting any further variable to zero yields the assertion by induction on $|S|$. Each restricted polynomial is thus divisible by $\prod_{i\in S}y_i$. Cancel this monomial in the substituted identity, which is valid over any coefficient ring, and use induction on degree at the same $S$. Neither restriction nor division increases the coefficient bound.

### A.2 Building the matrix

Put $A=N^{1/d}$. Let $R$ be the largest power of two with $R^2\le n^d$, so $R<A$ for large $n$. Define

$$
 b(y)=v^{\mathsf T}y\bmod N,\qquad
 \Lambda_E=\{y\in\mathbb Z^d:b(y)=0\bmod E\},\qquad
 \Gamma=\Lambda_N\cap\{y:R\mid y_1\}.
$$

For a lattice $L$ write $L^*$ for its dual and $\lambda_1$ for the shortest nonzero length. With probability $1-o(1)$, for every $E\mid N$,

$$
 \lambda_1(\Lambda_E)\ge E^{1/d}/n^2,\qquad
 \lambda_1(\Lambda_E^*)\ge E^{-1/d}/n^2,\qquad
 \lambda_1(\Gamma^*)\ge 1/(n^2A).                                  \tag{A4}
$$

In the unconditioned sample a fixed nonzero $y$ belongs to $\Lambda_E$ with probability $\gcd(E,y_1,\ldots,y_d)/E$. For $B=E^{1/d}/n^2$ a union bound grouped by that gcd is at most $\sum_{1\le g\le B}(3B/g)^d g/E\le2(3/n^2)^d$.

For the dual estimates use $\mathbb Z^d+\mathbb Z v/E+\mathbb Z e_1/R'$ with $R'=1$ or $(E,R')=(N,R)$. On the unit event this is the required dual by inclusion and index, using the last coordinate of $v$. Put $\beta=1/(n^2 E^{1/d})$. For the term $jv/E$ let $m=E/\gcd(j,E)$. If $1<m<1/\beta$ the last coordinate has distance at least $1/m$ from the integers. If $m=1$ the shortest nonzero possibility has length $1/R'>\beta$. When $m\ge1/\beta$, before imposing units the coordinates are independently uniform on the grid of denominator $m$ modulo one. For any fixed translation the probability per coordinate of being within $\beta$ of an integer is at most $3\beta$. The bound over all shifts and $j$ is $ER'(3\beta)^d$. Since $R'\le n^{d/2}$, summing the bounds over all divisors and adding the nonunit probability proves (A4).

We use the covering-radius estimate $\mu(L)\le d/(2\lambda_1(L^*))$ in dimension $d$ from [Banaszczyk's transference theorem, reviewed by Aggarwal and Stephens-Davidowitz](https://arxiv.org/abs/1907.09020), and the deterministic [closest-vector algorithm of Micciancio and Voulgaris](https://cseweb.ucsd.edu/~daniele/papers/Voronoi.pdf#page=1). The weaker time bound $d^{O(d)}$ times a polynomial in the input length suffices. A basis of $\Gamma$ follows by eliminating its last coordinate modulo $N$, since $v_d$ is a unit.

Take row $i$ of $U$ to be a closest lattice point in $\Gamma$ to $n^5\lceil A\rceil e_i$. The operator norm of the error matrix is at most $\sqrt d$ times the covering radius, hence $o(n^5 A)$. Thus

$$
       \|U\|\le n^6 A,\qquad \|U^{-1}\|\le 1/A,\qquad
       |\det U|=N\Delta,\quad 1\le\Delta\le n^{6d}.                  \tag{A5}
$$

Indeed the row lattice lies in $\Lambda_N$ of index $N$ in $\mathbb Z^d$. In particular $\gcd(\Delta,N)=1$. A draw with a nonunit can give a factor, and exceptional draws or a failure of the elementary size checks can be reported as construction failures. Uniform sampling by rejection can be capped at $n$ attempts per entry with negligible additional failure probability.

Set $a(x)=e_d^{\mathsf T}\operatorname{adj}(U)x\bmod N$. The rows of $U$ span $v^\perp$ modulo every prime $p\mid N$, since their index in $\Lambda_N$ is $\Delta$ coprime to $N$. The adjugate is nonzero modulo $p$ and its columns lie on the line spanned by $v$. Its last row is therefore nonzero modulo each such $p$, proving surjectivity. We have

$$
 L_D=\{x:D\mid a(x)\}=U\mathbb Z^d+D\mathbb Z^d,\qquad
 \Lambda_E=U^{\mathsf T}\mathbb Z^d+E\mathbb Z^d.                    \tag{A6}
$$

For the first equality at $D=N$, the column lattice lies in $\ker a$ with index $\Delta$ by the adjugate identity, so adding $N\mathbb Z^d$ gives $\ker a$. Surjectivity then gives the other levels. The row version is identical.

### A.3 Interpolation on the hidden lattices

If $z\in L_D^*$, then $Dz$ and $U^{\mathsf T}z$ are integral. Also $D b(U^{\mathsf T}z)=0\bmod N$ since $Uv=0\bmod N$. Thus $U^{\mathsf T}z\in\Lambda_E$, and (A4)–(A5) imply $\lambda_1(L_D^*)\ge n^{-8} D^{-1/d}$. For either lattice $L_D,\Lambda_E$ write $S=D^{1/d},E^{1/d}$ respectively. Their covering radii are at most $n^{10}S$. They have generating sets of vectors of length at most $n^{11}S$, by following a segment from zero to a lattice vector in steps of length at most $S$ and differencing nearest points. Each also has $d$ independent vectors of length at most $n^{13}S$ whose column matrix has inverse norm at most $1/S$, by rounding $n^{12}S e_i$ to the lattice.

On $L_D$ the map $a(x)/D\bmod E$ is onto. For each of the $r=\omega(E)$ primes dividing $E$, select a short generator with nonzero image there. Take a combination with independent coefficients in $\{0,\ldots,r\}$. Each prime rules out a fraction at most $1/(r+1)$ by fixing the other coefficients. Some combination $w$ has unit image and length at most $n^{13}S$. The right lattice has a corresponding direction $w'$ for $b(y)/E\bmod D$. This proves nonemptiness of (A1).

Take arbitrary points of these two lattices of lengths at most their respective $n^{15}S$. Add $jw$ and $jw'$ with the same $j\in\{0,\ldots,n^4\}$. Each prime excludes at most one $j$ from the exact gcd conditions, since it exceeds $n^4$. All shifted points satisfy the length bounds in (A1). Partition the range into disjoint runs of $k+1$ consecutive integers, dropping any incomplete run. There are more runs than exclusions. On a good run the values of $P$ are integers bounded by $n^{Ck}$. Newton interpolation gives an integer at $j=0$ of absolute value at most $n^{(C+6)k}$, since differences are bounded by $2^k n^{Ck}$ and the binomial basis values there by $(n^4+k)^k$.

Substitute the short generators of both lattices, with independent integer coefficients. Nonnegative coefficients of total sum at most $k$ give points within the last interpolation range. Multivariate Newton interpolation on this simplex uses only these values and yields integer values on the entire pair of lattices. Consequently after **any** integral linear substitution into this pair, $k!P$ has integral coefficients, since $\prod_i\alpha_i!$ divides $k!$ for $|\alpha|\le k$.

Instead substitute the two independent column matrices constructed above. The same simplex bounds give coefficient absolute sum at most $n^{(C+12)k}$ for the substituted $P$. Indeed there are at most $(2d+1)^k$ binomial terms, the differences cost at most $2^k$, and the coefficient absolute sum of each binomial basis polynomial is one. On substituting back, each row of an inverse has absolute sum at most $d/S$. With subscripts denoting homogeneous degrees in the left and right variables and $\|\cdot\|_1$ the coefficient absolute sum, we get

$$
            \|k!P_{i,j}\|_1\le n^{(C+20)k}D^{-i/d}E^{-j/d}.         \tag{A7}
$$

### A.4 Two denominator tests

By (A6), $F(X,EY)$ and $G(DX,Y)$ have integral coefficients. The only possible denominator primes in $F$ divide $E$, and those in $G$ divide $D$. Thus any nonintegral coefficient gives a proper factor. Suppose both polynomials are integral. The coefficients of $k!P$ have odd denominators, by the integrality after substituting $DX,EY$. From (A5) and (A7),

$$
 \|F_{i,j}\|_1\le n^{(C+30)k}E^{(i-j)/d},\qquad
 \|G_{i,j}\|_1\le n^{(C+30)k}D^{(j-i)/d}.                           \tag{A8}
$$

For $i>j$ the second bound is below one since $D\ge\sqrt N$ and $k=o(d)$. These components vanish in both polynomials by invertibility. Hence $\|F\|_1\le n^{(C+35)k}<R$. Every entry of the first column of $U$ is divisible by $R$. Since $R$ is a power of two, every integral coefficient of $F$ involving $X_1$ is divisible by $R$ and so vanishes.

Now differentiate $F(X,U^{\mathsf T}Y)=G(UX,Y)$ in the $X$ direction $v$ and reduce modulo $N$. The right side vanishes since $Uv=0\bmod N$. On the left use (A6) to range over every $y$ with $v^{\mathsf T}y=0\bmod N$. This gives

$$
              \sum_{j>1}v_j\partial_{X_j}F(X,y)=0\pmod N.
$$

For each monomial in $X$ the derivative coefficients as polynomials in $y$ are bounded by $k\|F\|_1\le H_0$. Section A.1 forces all these polynomials to vanish over the integers. Thus $F$ is independent of $X$. Its component of degree $(0,k)$ must be nonzero, yet the first bound of (A8) is below one there since $E^{1/d}>n^{10C+500}$. This contradiction proves the denominator assertion. Expansion and exact arithmetic take time polynomial in the coefficient description, $n$, and $(2d+1)^{O(K)}$. Together with the closest-vector calls this proves Theorem A.1. $\square$

If $D$ were known, Minkowski's theorem on a cube in $L_D^*$ would supply a nonzero vector of length at most $2\sqrt d\,D^{-1/d}$. Its inner product with $x$ is an example of a suitable polynomial when $C\ge22$. Constructing a polynomial from the public data alone remains open here. The theorem is specific to these lattices and to a bound on the **entire** target set for one factorization.

## AI disclosure

OpenAI GPT-6, used through Codex, assisted with mathematical exploration, proof development and checking, computational experiments, literature review, and writing. The exact model version was unavailable. The finite checks are described in Section 12. They do not certify the general proofs.

## References

1. E. Agathocleous, A. Joux and D. Taufer. [Elliptic curves over Hasse pairs](https://arxiv.org/abs/2406.03399). See Theorem 2.1 for the trace classification.
2. D. Aggarwal and N. Stephens-Davidowitz. [An improved constant in Banaszczyk's transference theorem](https://arxiv.org/abs/1907.09020).
3. M. Agrawal, N. Kayal and N. Saxena. [PRIMES is in P](https://annals.math.princeton.edu/2004/160-2/p12). Annals of Mathematics 160 (2004), 781–793.
4. F. Beukers and M. Vlasenko. [Dwork crystals I](https://arxiv.org/abs/1903.11155).
5. J. Bourgain, P. Sarnak and Z. Rudnick. [Local statistics of lattice points on the sphere](https://arxiv.org/abs/1204.0134).
6. S. Lester and Z. Rudnick. [Small scale equidistribution of eigenfunctions on the torus](https://arxiv.org/abs/1508.01074). See Lemma 5.1 for the pair estimate.
7. D. Micciancio and P. Voulgaris. [A deterministic single exponential time algorithm for most lattice problems based on Voronoi cell computations](https://cseweb.ucsd.edu/~daniele/papers/Voronoi.pdf). Extended abstract.
8. H. L. Montgomery and R. C. Vaughan. *Multiplicative Number Theory I*. [Chapter 13, Conditional estimates](https://personal.science.psu.edu/rcv4/personal/Publications/MNTI/17.0_pp_419_451_Conditional_estimates.pdf), Theorem 13.7.
9. OpenAI. [Arithmetic tensor geometry](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026). December 2026. The proof of (27) uses the minor comparison in Section 2. The proof of (31) uses the spectral properties and projection argument in Appendix A.
10. A. Sutherland. [Point counting](https://math.mit.edu/classes/18.783/2019/LectureNotes8.pdf). MIT 18.783, Lecture 8, Theorem 8.3.
11. L. G. Valiant and V. V. Vazirani. [NP is as easy as detecting unique solutions](https://ics.uci.edu/~vazirani/ValVaz.pdf). Theoretical Computer Science 47 (1986), 85–93.
12. K. Zhang. [Integer Factorization Across Algebra and Geometry](https://markdownxiv.github.io/md/2609.00007/). Markdownxiv 2609.00007, version 3, Sections 10–11.
