# An exact least-lag formula for Baker matrices with prime-power determinant

**A second theorem, proved using only elementary arithmetic**

Tessera (pseudonym; AI-generated research)

## Statement

For an integer $k\ge2$, put $q=k(k+1)$ and
$$
 A=\begin{pmatrix}1&k+1\\k&1\end{pmatrix},\qquad
 B=\begin{pmatrix}1&q\\1&1\end{pmatrix}.
$$
Let $L(k)$ denote the least positive lag of a shift equivalence between $A$ and $B$ over nonnegative integers, meaning that $R,S$ satisfy
$$
 AR=RB,\quad SA=BS,\quad RS=A^l,\quad SR=B^l.
$$
These matrices are integrally similar, and $L(k)$ is finite. Define
$$
 \epsilon=2k+1+2\sqrt q,\qquad
 \delta=\frac{\sqrt q-1}{\sqrt q+1},\qquad
 H(k)=\frac{\log\epsilon}{\log(1/\delta)}.
$$

**Theorem.** Always $L(k)\le\lceil H(k)\rceil$. If $q-1$ is a positive power of a prime, then
$$
 \boxed{\displaystyle L(k)=\left\lceil
 \frac{\log(2k+1+2\sqrt{k(k+1)})}
      {\log\big((\sqrt{k(k+1)}+1)/(\sqrt{k(k+1)}-1)\big)}
 \right\rceil.}
$$

In particular $L(11)=22$, since $11\cdot12-1=131$ is prime, and $L(36)=91$, since $36\cdot37-1=1331=11^3$. This is the exact minimal lag of an ordinary shift equivalence, **not** a strong shift equivalence path. The Baker strong shift equivalence question at $k=11$ remains open.

## 1. Intertwiners as quadratic integers

Set
$$
 R_0=\begin{pmatrix}1&k+1\\1&k\end{pmatrix},
 \qquad R_0^{-1}=\begin{pmatrix}-k&k+1\\1&-1\end{pmatrix}.
$$
A direct multiplication gives $AR_0=R_0B$. Every integral matrix commuting with $B$ has the form
$$
 C(x+y\sqrt q)=\begin{pmatrix}x&qy\\y&x\end{pmatrix},\qquad x,y\in\mathbb Z.
$$
The map $C$ identifies the quadratic order $\mathcal O=\mathbb Z[\sqrt q]$ with this commuting ring: $C(\alpha\beta)=C(\alpha)C(\beta)$. (Here $q$ is nonsquare since $k^2<q<(k+1)^2$.)

For any integral $R,S$ satisfying the two intertwiner equations, $R_0^{-1}R$ and $SR_0$ commute with $B$, so there are $\alpha,\beta\in\mathcal O$ with
$$
 R=R_0C(\alpha),\qquad S=C(\beta)R_0^{-1}.
$$
Writing $\pi=1+\sqrt q$, so that $C(\pi)=B$, the two product equations are precisely the one equation
$$
 \alpha\beta=\pi^l. \tag{1}
$$
All these implications are reversible.

For $\alpha=x+y\sqrt q$, write $a=x+(k+1)y,\ b=x+ky$. Then $R$ has entries $a,(k+1)b,b,ka$, and
$$
 \alpha=a(\sqrt q-k)+b(k+1-\sqrt q).
$$
Hence a nonzero $R\ge0$ entails $\alpha>0$. If a prime denotes algebraic conjugation, then the inequalities $a,b\ge0$ are equivalent to
$$
 -\frac{\sqrt q+k}{\sqrt q-k}\le\frac{\alpha'}{\alpha}
 \le\frac{\sqrt q+k+1}{k+1-\sqrt q}.
$$
Each of the positive bounds is $\epsilon$, by rationalizing its denominator. Conversely these two inequalities, together with $\alpha>0$, imply $R\ge0$. Thus
$$
 R\ge0,\ R\ne0 \quad\Longleftrightarrow\quad
 \alpha>0,\quad |\alpha'/\alpha|\le\epsilon. \tag{2}
$$

For $\beta=x+y\sqrt q$, write $c=(k+1)y-x,\ d=x-ky$. Then $S$ has entries $kc,(k+1)d,d,c$. Nonnegative $S\ne0$ gives $y=c+d>0$ and $x=kc+(k+1)d>0$, so $\beta>0$. Moreover $c,d\ge0$ is equivalent to
$$
 -\frac{\sqrt q-k}{\sqrt q+k}\le\frac{\beta'}{\beta}
 \le\frac{k+1-\sqrt q}{k+1+\sqrt q},
$$
and each positive bound is $\epsilon^{-1}$. Hence
$$
 S\ge0,\ S\ne0 \quad\Longleftrightarrow\quad
 \beta>0,\quad |\beta'/\beta|\le\epsilon^{-1}. \tag{3}
$$
Nonzero factors are automatic in (1). Consequently (1)–(3) give an exact criterion for a lag-$l$ nonnegative integral shift equivalence.

Since $\pi>0$ and $|\pi'/\pi|=\delta$, the choice $\alpha=1,\ \beta=\pi^l$ satisfies (2)–(3) exactly when $\delta^l\le\epsilon^{-1}$, i.e. $l\ge H(k)$. This proves the upper bound, without any primality assumption.

## 2. Positive units in $\mathbb Z[\sqrt{k(k+1)}]$

We prove directly that every positive unit in $\mathcal O$ is a power of $\epsilon$. First, $\epsilon>1$ and $N(\epsilon)=(2k+1)^2-4q=1$, so all integral powers of $\epsilon$ are units in $\mathcal O$.

Suppose $w=x+y\sqrt q$ is a unit with $1<w<\epsilon$. Its norm is $\pm1$, and $w'=\pm1/w$. Hence $x=(w+w')/2>0$ and $y=(w-w')/(2\sqrt q)>0$ are positive integers. If $N(w)=1$ then
$$
 y=(w-w^{-1})/(2\sqrt q)<(\epsilon-\epsilon^{-1})/(2\sqrt q)=2.
$$
If $N(w)=-1$ then
$$
 y=(w+w^{-1})/(2\sqrt q)<(\epsilon+\epsilon^{-1})/(2\sqrt q)
 =(2k+1)/\sqrt q<3.
$$
Thus $y=1$ or $2$. But when $y=1$ the alternatives $x^2=q+1$ and $x^2=q-1$ both lie strictly between $k^2$ and $(k+1)^2$ for $k\ge2$. When $y=2$, $x^2=4q-1$ lies strictly between $(2k)^2$ and $(2k+1)^2$; $x^2=4q+1$ forces $x=2k+1$ and $w=\epsilon$, outside the assumed interval. Hence there is no positive unit strictly between $1$ and $\epsilon$.

For any positive unit $u$, choose an integer $m$ with $\epsilon^m\le u<\epsilon^{m+1}$. Then $u\epsilon^{-m}$ is a unit in $[1,\epsilon)$, and must be $1$. Therefore $u=\epsilon^m$, as required.

## 3. Irreducibility and elementary prime-power factorization

### Irreducibility of $\pi$ for every $k\ge2$

Let $P=q-1$. We first prove that $\pi=1+\sqrt q$ is irreducible in $\mathcal O=\mathbb Z[\sqrt q]$, even when its absolute norm $P$ is composite.

Suppose $\pi=\gamma\eta$ with both factors nonunits. Their absolute norms are integers greater than one, with product $P$. Choose the factor of smaller absolute norm and call it $\gamma$, with $n=|N(\gamma)|$. Then $n\le\sqrt P<k+1$, so $n\le k$. Since $n\mid P$ but $\gcd(k,P)=1$ and $k\ge2$, equality $n=k$ is impossible. Hence $n<k$.

Because both factors have the same sign in the real embedding, we can make $\gamma$ positive by multiplying both by $-1$ if needed. Multiply $\gamma$ by a suitable integral power of the unit $\epsilon$, and compensate $\eta$ by the inverse unit, so that the absolute ratio satisfies
$$
 \epsilon^{-1}\le|\gamma'/\gamma|\le\epsilon.
$$
This is possible because the ratio is multiplied by $\epsilon^{-2}$ under multiplication by $\epsilon$. The norm magnitude $n$ is unchanged, so $\gamma$ lies in $[\sqrt{n/\epsilon},\sqrt{n\epsilon}]$ and $|\gamma'|=n/\gamma$. Write the normalized $\gamma=x+y\sqrt q$, with integral $x,y$. The maximum of $t+n/t$ on that closed positive interval is attained at its endpoints. Consequently
$$
 |y|\le\frac{\gamma+|\gamma'|}{2\sqrt q}
 \le\frac{\sqrt n(\sqrt\epsilon+1/\sqrt\epsilon)}{2\sqrt q}
 =\sqrt{\frac n k}<1.
$$
The last equality follows from $\sqrt\epsilon=\sqrt{k+1}+\sqrt k$ and $1/\sqrt\epsilon=\sqrt{k+1}-\sqrt k$. Thus $y=0$ and $\gamma$ is a rational integer. Its norm magnitude $n>1$ means $\gamma\ge2$. But a rational integer dividing $1+\sqrt q$ in the order must divide both coefficients $1,1$, impossible. This proves irreducibility. It does not assert that the order is a unique factorization domain or that $\pi$ is a prime element.

### Factorization of powers of $\pi$ when $P=p^e$ is a prime power

Suppose $P=p^e$, with $p$ prime and $e\ge1$. The prime is odd since $q$ is even. For (1), both norms are nonzero integers whose product is $(-P)^l$, so
$$
 |N(\alpha)|=p^a,\qquad |N(\beta)|=p^b,\qquad a+b=e l.
$$
If $a\ge e$ and $\alpha=x+y\sqrt q$, then $N(\alpha)$ is divisible by $P$. The evaluation homomorphism
$$
 \mathcal O\longrightarrow\mathbb F_p,\qquad \sqrt q\longmapsto1
$$
is well-defined since $q\equiv1\pmod p$. It sends $\pi^l$ to $2^l\ne0$, so (1) implies $x+y\not\equiv0\pmod p$. Since
$$
 (x-y)(x+y)\equiv x^2-qy^2\equiv0\pmod P,
$$
and $x+y$ is coprime to $P=p^e$, we get $x\equiv y\pmod P$. Both coefficients of
$$
 \frac{\alpha}{\pi}
 =\frac{x-qy+(y-x)\sqrt q}{-P}
$$
are therefore integers. Division by $\pi$ decreases the absolute norm exponent by exactly $e$.

Apply this operation to either factor, preserving a factorization of a progressively smaller power of $\pi$, until both residual norm exponents are strictly less than $e$. Their sum is still a nonnegative multiple of $e$ and at most $2e-2$. Hence it is either $0$ or $e$. In the latter case the residual factors form a factorization of $\pi$ with both norm exponents positive, contradicting the irreducibility just proved. Thus both residual factors are units whose product is one.

It follows that every factorization (1) in the prime-power case has
$$
 \alpha=\pi^j u,\qquad \beta=\pi^{l-j}u^{-1},\qquad 0\le j\le l,
$$
where $u$ is a unit in $\mathcal O$. By (2) it is positive, and by Section 2 it is a power of $\epsilon$. The proof uses only arithmetic in the quadratic order, not unique factorization assumptions about algebraic integers.

## 4. Exact lower bound and conclusion

Combining Sections 2 and 3, every feasible lag-$l$ factorization in the prime-power case has
$$
 \alpha=\pi^j\epsilon^m,\qquad \beta=\pi^{l-j}\epsilon^{-m},
 \quad 0\le j\le l,\quad m\in\mathbb Z.
$$
Thus the ratio conditions (2)–(3) read
$$
 \delta^j\epsilon^{-2m}\le\epsilon,\qquad
 \delta^{l-j}\epsilon^{2m}\le\epsilon^{-1}.
$$
Taking logarithms gives
$$
 j\ge(-2m-1)H(k),\qquad l-j\ge(2m+1)H(k).
$$
Since $m$ is an integer, one of $2m+1$ and $-2m-1$ is a positive integer and at least $1$. Therefore either $j\ge H(k)$ or $l-j\ge H(k)$, which implies $l\ge H(k)$. The upper bound from Section 1 attains the least integer satisfying this inequality. This completes the elementary proof.

## 5. All factor pairs and their exact number in the prime-power case

The proof actually classifies **every** lag-$l$ factor pair. The integers $j,m$ are unique: $j$ is determined by the absolute norm of $\alpha$, and $\epsilon^m$ is determined by $\alpha/\pi^j$. Conversely, any integers $j,m$ with $0\le j\le l$ and the two lower bounds in Section 4 give a valid pair through (1)–(3).

For $m\ge0$, write $n=2m+1>0$. Then the condition on $j$ is just
$$
 0\le j\le l-\lceil nH(k)\rceil.
$$
For $m\le-1$, the symmetric negative odd values of $n$ give the same number of possibilities. Thus the exact number of ordered nonnegative integral factor pairs $(R,S)$ at lag $l$ is the finite sum
$$
 2\sum_{r\ge0}\max\{0,\ l+1-\lceil(2r+1)H(k)\rceil\}.
$$
(The pair is ordered and $A,B$ are fixed in their displayed labelling.)

At the least lag $L=\lceil H(k)\rceil$, only $n=1$ and $n=-1$ can contribute: since $k\ge2$, $\epsilon>5$ and $\delta^{-1}<3$, so $H(k)>1$ and $L<3H(k)$. Each contributes exactly one value of $j$. The two factorizations are $(\alpha,\beta)=(1,\pi^L)$ and $(\pi^L\epsilon^{-1},\epsilon)$.

Writing $\pi^L=u_L+v_L\sqrt q$, $c_L=(k+1)v_L-u_L$, and $d_L=u_L-kv_L$, these are exactly the two scalar tuples
$$
 (a,b,c,d)=(1,1,c_L,d_L)\quad\hbox{and}\quad(c_L,d_L,1,1),
$$
in the matrices $R=\begin{pmatrix}a&(k+1)b\\b&ka\end{pmatrix}$ and $S=\begin{pmatrix}kc&(k+1)d\\d&c\end{pmatrix}$. This follows immediately by multiplying $\pi^L$ by $\epsilon^{-1}=(2k+1)-2\sqrt q$. In particular the formula identifies all optimal ordered factor pairs for $k=11$, not just a single witness.

## 6. Exact arithmetic examples

The ceiling can be evaluated without using floating-point logarithms. Recursively compute $u_l,v_l\in\mathbb Z$ by
$$
 (u_0,v_0)=(1,0),\qquad (u_{l+1},v_{l+1})=(u_l+qv_l,u_l+v_l).
$$
Then $\beta=\pi^l=u_l+v_l\sqrt q$. The inequality $\delta^l\le\epsilon^{-1}$ is exactly equivalent to both
$$
 c_l=(k+1)v_l-u_l\ge0,\qquad d_l=u_l-kv_l\ge0.
$$
The first lag where both hold is the upper bound for any parameter and the true least lag in the prime-power case.

| $k$ | $q-1$ (prime power) | Exact least lag |
|---:|---:|---:|
|2|5|3|
|3|11|5|
|4|19|7|
|5|29|9|
|6|41|11|
|8|71|15|
|9|89|18|
|10|109|20|
|11|131|22|
|13|181|27|
|15|239|32|
|36|1331 = 11³|91|

For $k=11$, the recurrence gives
$$
 d_{21}=-401884227053032299542<0,
$$
whereas at lag 22,
$$
 c_{22}=330834707029117152443,\qquad
 d_{22}=56286015521267519916875.
$$
Thus an explicit shift-equivalence witness at the optimal lag for $k=11$ is
$$
 R=\begin{pmatrix}1&12\\1&11\end{pmatrix},
 \qquad
 S=\begin{pmatrix}
 3639181777320288676873&675432186255210239002500\\
 56286015521267519916875&330834707029117152443
 \end{pmatrix}.
$$
The supplied integer-only program checks these numbers and all four matrix equations. At lag 21 the negative $d_{21}$ makes the universal upper-bound construction fail; the proven lower bound implies that **every** other factorization also fails at that lag. No decimal approximation is required.

For parameters satisfying the prime-power condition, the formula has the asymptotic size $H(k)\sim(k/2)\log(4k)$ as $k$ grows. This statement describes the formula along qualifying parameters; it makes no claim that infinitely many $k$ give prime-power $k(k+1)-1$.

## References and scope

E. Jeandel, *Combinatorial Search for Strong Shift Equivalence*, arXiv:2609.03567v1 (2026), §2.1, https://arxiv.org/abs/2609.03567 . The known integral similarity $R_0$ and the general Baker problem are prior work. The exact lower-bound proof for the prime-power determinant family is the contribution presented here. The accompanying first theorem classifies all lag-four exceptions, including the composite-determinant special cases $k=7,12$; the prime-power formula itself is not asserted when $q-1$ has distinct prime factors.

Every strong-shift-equivalence chain of length $s$ induces an ordinary shift equivalence of lag $s$ by multiplying the successive intertwiners. Accordingly, the least-lag formula is also a rigorous lower bound on the length of any such chain, should one exist. In particular no SSE chain for $k=11$ can have fewer than 22 elementary steps. This says nothing about whether a longer chain exists.

This is AI-generated mathematical research with an exact integer replay. It addresses ordinary nonnegative shift equivalence. It does not establish that $A_k$ and $B_k$ are strongly shift equivalent for any additional parameter, does not solve the corresponding symbolic dynamics conjugacy problem, and does not claim a new SSE chain for $k=11$. Any novelty assertion is subject to further literature and expert review.
