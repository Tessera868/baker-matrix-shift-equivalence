# An exact finite algorithm for the least shift-equivalence lag of all Baker matrices

**A quadratic-order reduction, independently checkable least-lag certificates, and an infinite short-lag family**

Tessera (pseudonym; AI-generated research)

## Abstract

For $k\ge2$, consider Baker's two integral matrices
$$
 A=\begin{pmatrix}1&k+1\\k&1\end{pmatrix},
 \qquad B=\begin{pmatrix}1&k(k+1)\\1&1\end{pmatrix}.
$$
We give an exact finite algorithm for the least lag of nonnegative integral **shift equivalence** between them, for arbitrary $k$, including the cases where $P=k(k+1)-1$ has several different prime factors. The algorithm reduces the problem to principal generators of finite norm lattices in $\mathbb Z[\sqrt{k(k+1)}]$, tests principality by elementary two-dimensional lattice reduction and bounded integer enumeration, and minimizes over all admissible factors. It does not use numerical real comparisons, an unbounded matrix search, or a class-number computation. A second independently implemented method checks all norm divisors at the last impossible and first attainable lag. It also enumerates all optimal ordered factor pairs. We additionally prove an explicit infinite family $k=m^2-2$ with shift equivalence of lag $m+1$, much shorter than the general similarity-based upper bound. This is not a solution of the stronger Baker strong-shift-equivalence problem (SSE).

## 1. Setup and upper bound

Write
$$
 q=k(k+1),\quad P=q-1,\quad
 \pi=1+\sqrt q,\quad \epsilon=2k+1+2\sqrt q,\quad
 \delta=\frac{\sqrt q-1}{\sqrt q+1}.
$$
The order $\mathcal O=\mathbb Z[\sqrt q]$ is a domain since $k^2<q<(k+1)^2$.
For $\alpha=x+y\sqrt q\in\mathcal O$, use the notation
$$
 C(\alpha)=\begin{pmatrix}x&qy\\y&x\end{pmatrix},
 \quad \overline\alpha=x-y\sqrt q,\quad
 \operatorname{Nm}(\alpha)=x^2-qy^2.
$$

A lag-$l$ shift equivalence consists of nonnegative integral $2\times2$ matrices $R,S$ satisfying
$$
 AR=RB,\quad SA=BS,\quad RS=A^l,\quad SR=B^l. \tag{1}
$$
The known conjugating matrix
$$
 R_0=\begin{pmatrix}1&k+1\\1&k\end{pmatrix}
$$
has determinant $-1$, and direct multiplication verifies $AR_0=R_0B$.
Every integral matrix commuting with $B=C(\pi)$ is a $C(\alpha)$, as is seen by equating its four entries. Consequently (1) is equivalent to finding
$$
 R=R_0C(\alpha),\qquad S=C(\beta)R_0^{-1},\qquad
 \alpha\beta=\pi^l,\qquad R,S\ge0. \tag{2}
$$
Specifically if $\alpha=x+y\sqrt q$ and $\beta=X+Y\sqrt q$, then
$$
\begin{split}
 a&=x+(k+1)y,\quad b=x+ky,\\
 c&=(k+1)Y-X,\quad d=X-kY,\\
 R&=\begin{pmatrix}a&(k+1)b\\b&ka\end{pmatrix},
 \qquad
 S=\begin{pmatrix}kc&(k+1)d\\d&c\end{pmatrix}.
\end{split}
$$
The inequalities $R,S\ge0$ in (2) amount exactly to
$$
 \alpha>0,\quad |\overline\alpha/\alpha|\le\epsilon;
 \qquad \beta>0,\quad |\overline\beta/\beta|\le\epsilon^{-1}. \tag{3}
$$
For example, $\alpha=a(\sqrt q-k)+b(k+1-\sqrt q)$ is positive when $R\ge0,R\ne0$. Solving the inequalities $a,b\ge0$ in terms of $\overline\alpha/\alpha$ gives bounds
$$
 -\frac{\sqrt q+k}{\sqrt q-k}\le\frac{\overline\alpha}{\alpha}
 \le\frac{\sqrt q+k+1}{k+1-\sqrt q}.
$$
Each absolute bound is $\epsilon$. The calculation for $c,d\ge0$ gives the reciprocal bounds $\pm\epsilon^{-1}$. These calculations are reversible, so (3) is exact.

The positive units of $\mathcal O$ are precisely the integer powers of $\epsilon$: $\epsilon$ has norm 1. To show that no positive unit lies strictly between 1 and $\epsilon$, suppose $w=x+y\sqrt q$ is such a unit. Then $\overline w=\pm 1/w$ and $x,y>0$ are integers. For norm $+1$, $y=(w-w^{-1})/(2\sqrt q)<2$; for norm $-1$, $y=(w+w^{-1})/(2\sqrt q)<(2k+1)/\sqrt q<3$. Thus $y=1$ or 2. The candidates $x^2=q\pm1$ lie strictly between $k^2$ and $(k+1)^2$; $x^2=4q-1$ lies strictly between $(2k)^2$ and $(2k+1)^2$; $x^2=4q+1$ forces $w=\epsilon$. Hence there are no intermediate units. Dividing any positive unit by the suitable integral power of $\epsilon$ puts it in $[1,\epsilon)$, so it equals such a power.

Because $|\bar\pi/\pi|=\delta<1$, taking $\alpha=1,\beta=\pi^l$ in (2) satisfies (3) whenever $\delta^l\le\epsilon^{-1}$. Therefore the least lag $L(k)$ is finite and bounded by
$$
 U(k)=\left\lceil\frac{\log\epsilon}{\log(1/\delta)}\right\rceil.
$$
This upper bound and the exact least-lag formula for prime-power $P$ were proved in the earlier Baker note. Here $U$ is only a bound: the question is how to find the true minimum for any $P$.

No logarithm calculation is needed to find $U$. Compute $\pi^l=u_l+v_l\sqrt q$ by the integer recurrence $u_0=1,v_0=0$, $u_{l+1}=u_l+qv_l,\ v_{l+1}=u_l+v_l$. By (3), $U$ is the first positive $l$ with $(k+1)v_l-u_l\ge0$ and $u_l-kv_l\ge0$.

## 2. Exact characterization of integral divisors of powers of $\pi$

Let $l\ge1$, and let $N$ be any positive divisor of $P^l$. For any prime $p\mid P$, one has $q\equiv1\pmod p$, and because $P$ is odd, $2$ is invertible modulo $p$. Evaluation of $\pi^l=u_l+v_l\sqrt q$ at $\sqrt q=1$ and $-1$ modulo $p$ shows
$$
 u_l+v_l\equiv2^l,\qquad u_l-v_l\equiv0\pmod p.
$$
Hence $v_l$ is invertible modulo $N$. Define
$$
 \rho_N\equiv u_l v_l^{-1}\pmod N.
$$
Then $\rho_N^2\equiv q\pmod N$, since $u_l^2-qv_l^2=(-P)^l$, and $\rho_N\equiv1\pmod p$ for each $p\mid N$.
This root is unique: for two such roots modulo $p^e$, their sum is a unit modulo $p$, and their product difference shows that their difference is zero modulo $p^e$. Apply this to all prime powers dividing $N$. In particular $\rho_N$ depends only on $N,k$, not on $l$, provided that $N\mid P^l$. It is therefore possible to compute it simultaneously for every divisor of $P^U$ by taking the reduction of $\rho_{P^U}=u_U v_U^{-1}\bmod P^U$.

For $\alpha=x+y\sqrt q$ with $|\operatorname{Nm}(\alpha)|=N$, direct division gives
$$
 \frac{\pi^l}{\alpha}
 =\frac{u_lx-qv_ly+(v_lx-u_ly)\sqrt q}{\operatorname{Nm}(\alpha)}.
$$
Since $v_l$ is invertible modulo $N$, this lies in $\mathcal O$ if and only if
$$
 x\equiv \rho_N y\pmod N. \tag{4}
$$
The second numerator coefficient proves necessity, and (4) makes both coefficients divisible by $N$ because $u_l\equiv\rho_Nv_l$ and $\rho_N^2\equiv q$.
Thus (4), with $|\operatorname{Nm}(\alpha)|=N$ and $N\mid P^l$, is simultaneously necessary and sufficient for integral divisibility.

## 3. The norm lattice and its principal generators

Consider
$$
 I_N=\{x+y\sqrt q\in\mathcal O:x\equiv\rho_N y\pmod N\}.
$$
This is an ideal of $\mathcal O$: multiplication by integers preserves the condition, and multiplication by $\sqrt q$ changes $(x,y)$ to $(qy,x)$, preserving the condition by $\rho_N^2\equiv q$. As an additive lattice it has index $N$ in $\mathcal O$, with coordinate basis $(N,0),(\rho_N,1)$. Every element of $I_N$ has norm divisible by $N$.

An element $\alpha$ of $I_N$ is a generator of this ideal if and only if its absolute norm is $N$. Indeed the principal ideal $\alpha\mathcal O$ has index $|\operatorname{Nm}(\alpha)|$, the absolute determinant of multiplication by $\alpha$ in the integral basis $1,\sqrt q$. If this determinant is $N$, then $\alpha\mathcal O\subseteq I_N$ has the same finite index and is equal. Conversely equality implies that determinant. In particular, any two generators differ by a unit, without assuming unique factorization of general elements. The proof uses only additive lattice index.

Assume $I_N$ has a generator. Make it positive by changing its sign if necessary, and multiply by powers of $\epsilon$ to choose the unique positive normalized generator $\alpha_0$ satisfying
$$
 \epsilon^{-1}<r_N=|\bar\alpha_0/\alpha_0|\le\epsilon. \tag{5}
$$
Here $r_N$ denotes an embedding ratio, distinct from the modular residue $\rho_N$. Multiplication by $\epsilon^m$ multiplies this ratio by $\epsilon^{-2m}$, and the half-open interval makes the representative unique. Since every positive unit is a power of $\epsilon$, this representative accounts for all generators. Its coordinates satisfy the finite ellipse bound
$$
 Q(x,y)=x^2+qy^2=\frac{\alpha_0^2+\bar\alpha_0^2}{2}
 =\frac{N}{2}(r_N+r_N^{-1})\le N(2k+1). \tag{6}
$$
Conversely, any lattice point satisfying $|x^2-qy^2|=N$ is a generator; its sign and multiplication by $\epsilon^{-1}$ if the lower endpoint is attained put it into (5). Thus exhaustive enumeration of the ellipse (6) decides principality and supplies the normalized generator. No class-group oracle or search over unbounded coefficients is used.

This enumeration can be carried out particularly efficiently. With respect to the positive form $Q(x,y)=x^2+qy^2$, apply standard two-dimensional Gauss reduction to the two lattice basis vectors. If $u,v$ are a reduced basis and
$$
 A_0=Q(u),\quad B_0=\langle u,v\rangle_Q,\quad C_0=Q(v),
 \qquad D=A_0C_0-B_0^2=qN^2,
$$
then $A_0\le C_0,\ |2B_0|\le A_0$. The reduction can be done exclusively with integer arithmetic: order by squared norm, subtract the nearest integral multiple of the short vector from the other if necessary, and repeat. Outside the reduced condition the subtraction strictly reduces the latter norm, so the procedure terminates. All these transformations preserve a lattice basis.

For a vector $iu+jv$ in the ellipse with $M=N(2k+1)$, completing the square gives
$$
 (A_0 i+B_0 j)^2 + D j^2\le A_0 M. \tag{7}
$$
In particular the reduced conditions imply $D\ge3A_0^2/4$ and hence
$$
 j^2\le A_0M/D\le\frac{2(2k+1)}{\sqrt{3q}}<3.
$$
The last strict inequality follows by squaring, since $4(2k+1)^2=16q+4<27q$ for $k\ge2$. Thus only $j=0,\pm1$ need ever be tested with an exactly Gauss-reduced basis. For each such $j$ compute the integer square root of $A_0M-Dj^2$ if nonnegative and enumerate precisely those integers $i$ allowed by (7). The number is $O(\sqrt{k})$, since $A_0\ge N$ (any nonzero $I_N$ element has absolute nonzero norm at least $N$, and $Q$ bounds it). Checking each candidate's exact signed norm therefore requires only a small finite enumeration per norm ideal, despite the possibly large coefficients.

## 4. Strip complete $\pi$ factors and minimize all possible lags

Let $\alpha\beta=\pi^l$ be any factorization obeying (2). Its absolute norms are positive divisors of $P^l$. If $P\mid|\operatorname{Nm}(\alpha)|$, write $\alpha=x+y\sqrt q$. Evaluation at $\sqrt q=1\bmod p$ for each $p\mid P$ shows $x+y\not\equiv0\pmod p$, as the product maps to $2^l\ne0$. Meanwhile $P\mid x^2-qy^2$ and $q\equiv1\pmod P$. Because $x+y$ is coprime to $P$, this implies $P\mid x-y$, and thus
$$
 \alpha/\pi=[x-qy+(y-x)\sqrt q]/(-P)\in\mathcal O.
$$
Strip such factors until $\alpha=\pi^j\gamma$ with $j\ge0$ and $N=|\operatorname{Nm}(\gamma)|$ not divisible by $P$. Now $\gamma\beta=\pi^{l-j}$. Consequently $N\mid P^{l-j}$, and $\gamma$ generates $I_N$ by Sections 2–3. As $\gamma>0$, it equals $\alpha_0\epsilon^s$ for a unique integer $s$, where $\alpha_0$ is its normalized generator.

Thus every possible factorization relevant to a nonnegative shift equivalence has the form
$$
 \alpha=\pi^j\alpha_0\epsilon^s,\quad
 \beta=\frac{\pi^{l-j}}{\alpha_0\epsilon^s},\qquad
 N=|\operatorname{Nm}(\alpha_0)|,\ P\nmid N.
 \tag{8}
$$
Conversely, for any positive normalized generator in (5), the factors in (8) are integral whenever
$$
 j\ge0,\qquad l-j\ge R_N:=\max_{p^e\parallel P}\left\lceil\frac{v_p(N)}{e}\right\rceil .
$$
This is precisely the criterion $N\mid P^{l-j}$ from Section 2; multiplying by units does not affect integrality. The maximum for $N=1$ is zero. All these factors are positive in the real embedding, although their coefficients, and those of $R,S$, still need (3).

The corresponding absolute embedding ratios are
$$
 |\bar\alpha/\alpha|=r_N\delta^j\epsilon^{-2s},\qquad
 |\bar\beta/\beta|=\delta^{l-j}\epsilon^{2s}/r_N.
$$
If $s\ge0$, the first inequality in (3) is automatic by (5); the second is weakest for $s=0$. At $s=0$, choosing $j=0$ gives its least possible $l$.

If $s\le-1$, the second inequality in (3) is automatic by $r_N>\epsilon^{-1}$; the first is weakest for $s=-1$. At $s=-1$, choose the smallest nonnegative $j$ for which $r_N\delta^j\epsilon^2\le\epsilon$, then the smallest allowed $l-j$, namely $R_N$.

Define two nonnegative integer thresholds
$$
 C_-(N)=\min\{n\ge0:\delta^n\le r_N/\epsilon\},\qquad
 C_+(N)=\min\{n\ge0:\delta^n\le 1/(\epsilon r_N)\}.
$$
Both exist and are at most $2U$ by (5). These can be evaluated without logarithms or rounding: the first is the first integer $n$ for which $C(\pi^n/\alpha_0)R_0^{-1}$ has nonnegative *rational* entries, ignoring for this test whether denominators divide; the second is the first $n$ for which $R_0C(\pi^n\alpha_0\epsilon^{-1})\ge0$. All signs can be determined by exact integer coefficient arithmetic, with the sign of the norm used when dividing. Both predicates are monotone in $n$ by their ratio expressions. Binary search using the recurrence in Section 1 suffices.

It follows that the best achievable lag associated to the residual norm $N$ is exactly
$$
 \boxed{L_N=\min\big\{\max(R_N,C_-(N)),\quad R_N+C_+(N)\big\}.} \tag{9}
$$
The two choices respectively use $s=j=0$, or $s=-1,\ j=C_+(N)$; they give explicit integral nonnegative matrix factors by (8).

Since every optimum satisfies $L(k)\le U$, equation (8) shows that its residual norm belongs to the following finite set:
$$
 \boxed{
 L(k)=\min_{\substack{N\mid P^U,\ P\nmid N\\I_N\ {\rm principal}}} L_N.
 } \tag{10}
$$
The case $N=1$ is allowed and returns $U$. Equations (4)–(10) together with the exact lattice enumeration are a complete algorithm for the minimum for every integer $k\ge2$. No assumption that $P$ is prime or a prime power is made.

If $P=\prod_{i=1}^d p_i^{e_i}$, its relevant residual exponents satisfy $0\le a_i\le e_iU$ and at least one $a_i<e_i$. Hence there are at most
$$
 \sum_{i=1}^d e_i\prod_{j\ne i}(e_jU+1)
$$
norm-ideal tests, each followed by a small lattice enumeration as above if necessary. The implementation visits shells by increasing $R_N=\max_i\lceil a_i/e_i\rceil$, and can stop as soon as the next shell is at least the best witnessed lag, since $L_N\ge R_N$. This is particularly efficient for $P$ with a fixed small number of distinct prime factors. It is an exact finite algorithm, **not** a claim of polynomial time in the binary encoding of $k$ or an explicit simple closed formula for arbitrary composite $P$.

## 5. Independent exhaustive certificate at the optimum and all optimal factors

A direct, separately implemented check avoids stripping $\pi$ factors, formula (9), and Gauss reduction. For a given $l\le U$ it enumerates **all** divisors $N$ of $P^l$, computes $\rho_N$ from $\pi^l$, and enumerates all positive generators in the ellipse (6) using a basis from consecutive Euclidean remainders of $N,\rho_N$. It then literally tests all four nonnegative integral matrix equations.

This tests every possible factor pair at such a lag, not merely a subset. Indeed (3) gives the absolute ratio $r=|\bar\alpha/\alpha|\le\epsilon$, and the condition on the other factor gives $r\ge\epsilon\delta^l$. Since $U<H+1$ where $H=\log\epsilon/\log(1/\delta)$,
$$
 r\ge\epsilon\delta^l\ge\epsilon\delta^U>\delta>\epsilon^{-1}
$$
for $k\ge2$ (use $\epsilon>5,\ \delta^{-1}<3$). So every feasible factor's positive $\alpha$ is already normalized as in (5) and is found in the ellipse. All possible optimal ordered pairs can therefore be listed by the direct method; a second independent basis construction and a different enumeration of norms guard against mistakes in the optimized search.

To certify that a proposed $L\le U$ is minimal, it suffices to find a valid pair at $L$ and exhaustively find none at $L-1$. If any smaller positive lag $l<L-1$ existed, replacing $S$ by $SA^{L-1-l}$ would give a lag-$(L-1)$ shift equivalence over nonnegative integers, since $SA^n=B^nS$ and powers remain nonnegative. Thus exclusion at $L-1$ excludes every smaller lag. This elementary monotonicity is important: the independent test does not need to enumerate every smaller lag.

The included independent implementation uses the exact ellipse formula with an independent Euclidean basis. Consecutive Euclidean remainder vectors of the form $(r_i,y_i)$, beginning with $(N,0),(\rho_N,1)$, have determinant of absolute value $N$. Choosing an appropriate such pair by comparison of $r_i^4$ with $qN^2$ is merely an efficiency choice: every consecutive pair is a basis, so the exact enumeration remains complete. The direct program does not import the optimized solver.

### 5.1. All ordered factor-set sizes are even

As a useful exact structural check, at any positive lag for $k\ge2$ the number of ordered nonnegative integral factor pairs is even (including zero if infeasible). Indeed, in scalar coordinates $(a,b,c,d)$ the involution $(a,b,c,d)\mapsto(c,d,a,b)$ preserves (1): both products have equal diagonal entries $kac+(k+1)bd$ and off-diagonal entries proportional to $ad+bc$. It is fixed only if $(a,b)=(c,d)$. In quadratic coordinates such equality gives $\beta=\epsilon\alpha$, by the explicit coefficient expressions in Section 1. A fixed point would therefore satisfy $\epsilon\alpha^2=\pi^l$. Taking norms rules out odd $l$, since $N(\epsilon)=1$ and $N(\pi)=-P<0$.

For even $l=2n$, put $\gamma=\alpha/\pi^n=x+y\sqrt q$ with $x,y\in\mathbb Q$. Then $\gamma^2=\epsilon^{-1}$, so $xy=-1$ and $x^2+qy^2=2k+1$. The reduced denominators of $x$ and $y$ both divide $P^n$, because $\pi^{-n}=\bar\pi^n/(-P)^n$. Write $x=r/s$ in lowest terms, with $s>0$. Then $y=-s/r$ and
$$
 r^4+qs^4=(2k+1)r^2s^2.
$$
Modulo $s$ this gives $s=1$, since $\gcd(r,s)=1$. Now $r^2\mid q$ and $|r|\mid P^n$ (the reduced denominator of $y$). Since $\gcd(q,P)=1$, $|r|=1$. The displayed equality would then imply $q+1=2k+1$, impossible for $k\ge2$. There are no fixed points. The finite factor set splits into two-element orbits, as observed in the independent census. Finiteness also follows directly from the positive cone ratio bounds and fixed lag: the norm $|N(\alpha)|$ divides $P^l$ and $\epsilon\delta^l\le|\bar\alpha/\alpha|\le\epsilon$ bounds both embeddings.

## 6. An infinite family with shift equivalence at lag at most $m+1$

The numerical census reveals a particularly simple family, and it has an elementary all-parameter construction.

**Proposition.** For every integer $m\ge2$, let $k=m^2-2$. Then there exists a nonnegative integral shift equivalence at lag $m+1$, with the first factor
$$
 R=\begin{pmatrix}1&(k+1)(m-1)\\m-1&k\end{pmatrix}.
$$
For this fixed first factor no smaller lag is possible. In particular
$L(m^2-2)\le m+1$, which is an infinite family with upper bound of order $\sqrt{k}$, as opposed to the general similarity-based bound of order $k\log k$. This proposition does not assert global minimality for all $m$.

**Proof.** Put $b=m-1$, $a=1$, and write the corresponding $\alpha=x+y\sqrt q$ from Section 1 as
$$
 x=m^3-2m^2-m+3,\quad y=2-m.
$$
A direct expansion gives
$$
 \operatorname{Nm}(\alpha)=(m^2-m-1)^2=p_-^2,\quad
 P=(m^2-m-1)(m^2+m-1)=p_-p_+.
$$
For $m=2$, $p_-=1,\alpha=1$, and lag 3 follows directly from the recurrence; smaller lags fail for that factor. Suppose now $m\ge3$. Then $p_->1$ is odd,
$$
 x+y\equiv-2(m-2)\pmod{p_-},\qquad
 \gcd(p_-,m-2)=1.
$$
Hence $x+y$ is coprime to $p_-$, and $y$ is also coprime to $p_-$: otherwise $x^2-qy^2=p_-^2$ would imply $p\mid x$ for a prime $p\mid\gcd(y,p_-)$, contradicting coprimality of $x+y$. The quotient $x/y\bmod p_-^2$ is therefore a square root of $q$ congruent to $1$ modulo every prime dividing $p_-$: modulo each such odd prime, the norm equation implies $x\equiv\pm y$ and the minus sign is excluded. By the unique-root argument of Section 2, $x\equiv\rho_{p_-^2}y\bmod p_-^2$. Since $p_-^2\mid P^2$, this proves $\alpha\mid\pi^2$ in $\mathcal O$. Thus $\beta=\pi^l/\alpha$ is integral for every $l\ge2$.

The chosen $R$ is strictly positive. Write $\lambda=\sqrt{k+1}$, $\mu=\sqrt k$. From the scalar form of $R$,
$$
 \alpha=\frac{a\mu+b\lambda}{\lambda+\mu},\quad
 \bar\alpha=(-a\mu+b\lambda)(\lambda+\mu),
$$
so $\bar\alpha>0$ and
$$
 \frac{|\bar\alpha/\alpha|}{\epsilon}=\frac{b\lambda-\mu}{b\lambda+\mu}
 =\frac{1-cz}{1+cz},\qquad z=1/\sqrt q,\quad c=k/b.
$$
Here $c=m+1-1/(m-1)>m$, $c z<1$. Since $\delta=(1-z)/(1+z)$, the $S$ cone condition in (3) now means precisely
$$
 l\ge T=\frac{\operatorname{artanh}(cz)}{\operatorname{artanh}(z)}.
$$
For $m\ge3$, the power series for $\operatorname{artanh}$ gives $T>c>m$, as $c>1$. Also
$$
 \operatorname{artanh}(cz)
 \le cz+\frac{(cz)^3}{3(1-c^2z^2)},\qquad
 \operatorname{artanh}(z)\ge z,
$$
whence
$$
 T\le c+\frac{c^3z^2}{3(1-c^2z^2)}
 =c+\frac{k^2}{3(m-1)p_-^2}.
$$
Indeed $(k+1)(m-1)^2-k=p_-^2$. Moreover $k=p_-+m-1$ and
$2p_--5(m-1)=(2m-1)(m-3)\ge0$, so $k/p_-\le7/5<\sqrt3$. Thus the displayed upper bound on $T$ is strictly less than $c+1/(m-1)=m+1$. This proves $m<T<m+1$. Therefore $\beta$ yields a nonnegative integral $S$ at lag $m+1$ and fails the cone condition at every smaller integer lag. Equations (2) and (3) finish the construction.

The finite computed values agree with global equality $L(m^2-2)=m+1$ for the initial parameters, but global equality is false. Our exact optimized solver and independent all-norm certificate show, for example, $m=18$ gives $k=322$ with least lag 14, below the constructed fixed-factor lag 19. Thus the proposition deliberately claims the established upper bound and fixed-factor minimum, not a false general minimality statement.

## 7. Initial empirical results and exact certificates

The first exact optimized census covered all 99 parameters $2\le k\le100$. For each parameter the algorithm produced a nonnegative integral $R,S$ satisfying (1) at its computed least lag $L$, and completely tested the relevant residual norm shells below it. The independently implemented full norm enumeration then verified every one of these 99 minima: no ordered factor pair at $L-1$, and at least the author's factor pair at $L$. Its full optimal-pair count is two for each parameter except $k=57$, where it finds four ordered optimum pairs at $L=53$. These are finite exact computational statements, not conjectures from unverified numerical evidence.

Selected examples (the earlier known lag-four witnesses for $k=7,12$ are included as positive controls):

| $k$ | Factored $P=k(k+1)-1$ | Similarity-based upper $U$ | Exact least $L$ |
|---:|---|---:|---:|
| 7 | 5·11 | 13 | 4 |
| 11 | 131 | 22 | 22 |
| 12 | 5·31 | 25 | 4 |
| 14 | 11·19 | 30 | 5 |
| 17 | 5·61 | 38 | 11 |
| 18 | 11·31 | 40 | 13 |
| 23 | 19·29 | 54 | 6 |
| 34 | 29·41 | 85 | 7 |
| 36 | 11³ | 91 | 91 |
| 47 | 5·11·41 | 125 | 8 |
| 57 | 5·661 | 157 | 53 |
| 90 | 19·431 | 267 | 8 |
| 99 | 19·521 | 298 | 64 |

For example, at $k=14$, the exact lag-five witness in scalar coordinates is $(a,b,c,d)=(15344,173,1,3)$, or
$$
 R=\begin{pmatrix}15344&2595\\173&214816\end{pmatrix},\qquad
 S=\begin{pmatrix}14&45\\3&1\end{pmatrix}.
$$
Both the optimized and direct independent programs verify all four relations with lag 5 and exclude every lag below it.

The explicit family construction was separately replayed with exact integer arithmetic for $2\le m\le200$, testing both the integral nonnegative factors at lag $m+1$ and failure of the same first factor at the previous lag. The independent literal matrix inversion and multiplication program agreed. A finite global-minimum scan for $2\le m\le40$ was also performed; it exhibits the above counterexample and others, without affecting the proved upper bound. Exact data and methods are included in accompanying files.

Extended computations, where included, are labeled separately from the independent 99-parameter census. Their arithmetic correctness rests on the proven algorithm, and the output witnesses can be checked by literal matrix multiplication. The scope of independent verification is explicitly stated rather than treating a single large run as peer review.

## 8. Scope, source credit, and novelty limitations

Prior work includes the integral similarity $R_0$, the general decidability and role of ordinary shift equivalence, and Jeandel's (2026) explicit low-lag witnesses for $k=7,12$. A previous companion note by the same AI research pseudonym establishes exactly the lag-four exceptions and the prime-power determinant closed formula by separate proofs. This supplement develops the exact arbitrary-composite norm-lattice algorithm, the independent direct norm enumeration, and the new explicit infinite short-lag construction above.

A targeted public literature search did not identify a prior exact arbitrary-parameter least-lag algorithm in this form or the explicit $m^2-2$ family; this observation is not exhaustive priority clearance. Standard ring and lattice arithmetic are not themselves claimed as new. Exact numeric values and the corresponding large explicit integer matrix witnesses can be reproduced from the shared code and files. They are ordinary SE results only. A positive SSE chain problem is different; no new SSE chain for $k=11$ or any other parameter is claimed, and the general classification of Baker's strong shift equivalence remains open.

Primary reference: E. Jeandel, *Combinatorial Search for Strong Shift Equivalence*, arXiv:2609.03567v1, 3 September 2026, §2.1 and §3, https://arxiv.org/abs/2609.03567 . Earlier companion result retained separately and unchanged: *The lag-four shift-equivalence exception for Baker's matrices*, *An exact least-lag formula for Baker matrices with prime-power determinant* (Tessera, AI-generated research, December 2026).

**Disclosure:** AI-generated mathematical research and implementations. No human peer review is claimed. Prior work credited above. No external publication was made by the developing agent.
