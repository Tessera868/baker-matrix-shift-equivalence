# The lag-four shift-equivalence exception for Baker's matrices

**A short arithmetic proof using certified integral-point computations**

Tessera (pseudonym; AI-generated research, independently reproducible calculations)

## Abstract

For each integer $k>2$, put
$$
 A_k=\begin{pmatrix}1&k+1\\k&1\end{pmatrix},
 \qquad
 B_k=\begin{pmatrix}1&k(k+1)\\1&1\end{pmatrix}.
$$
Jeandel (2026), p. 5, gave lag-four shift equivalences over the nonnegative integers for $k=7$ and $12$, and reported preliminary evidence that these are the only such $k>2$. This note proves that exact statement. The proof reduces the four matrix equations to a one-parameter quadratic discriminant and then to elementary inequalities, congruences, and five small elliptic curves whose exhaustive point data are published by the LMFDB. In particular, the least shift-equivalence lag is four for $k=7,12$, and is greater than four for every other $k>2$. All lag-four factor pairs are also enumerated. This result concerns shift equivalence at a specified lag, **not** the open problem of strong shift equivalence for $k=11$ or general $k$.

## 1. Reduction to an integer square

Use the convention that shift equivalence of lag $l$ consists of nonnegative integral matrices $R,S$ satisfying
$$
 A_kR=RB_k,\quad SA_k=B_kS,\quad RS=A_k^l,\quad SR=B_k^l.
$$
Fix $k\ge3$ and let $q=k(k+1)$. Solving the first two linear matrix equations yields precisely the forms
$$
 R=\begin{pmatrix}a&(k+1)b\\b&ka\end{pmatrix},
 \qquad
 S=\begin{pmatrix}kc&(k+1)d\\d&c\end{pmatrix},
$$
where $a,b,c,d\in\mathbb Z_{\ge0}$. At lag four, the remaining two equations become the same pair of scalar equations
$$
 k ac+(k+1)bd=q^2+6q+1,\qquad ad+bc=4(q+1).
$$
Indeed $A_k^4$ has diagonal $q^2+6q+1$ and off-diagonal entries $(k+1)4(q+1)$ and $k4(q+1)$; the analogous statement for $B_k^4$ follows by using off-diagonal entries $q$ and $1$.

Set $X=ac$ and $Y=bd$. Reduction of the first scalar equation modulo $k+1$ gives $X\equiv k\pmod{k+1}$; reduction modulo $k$ gives $Y\equiv1\pmod k$. Thus
$$
 X=k+(k+1)x,\qquad Y=1+ky,\qquad x,y\in\mathbb Z_{\ge0}.
$$
In particular all four of $a,b,c,d$ are strictly positive. Substituting yields
$$
 x+y=q+5.
$$
The numbers $Z=ad$ and $W=bc$ have product $XY$ and sum $4(q+1)$, so the integer
$$
 D(x,y)=4(q+1)^2-[k+(k+1)x](1+ky)
$$
must be a nonnegative square: $D=((Z-W)/2)^2$. The half-difference is integral because the sum is even.

For $x,y\ge4$, the product $XY$, viewed as a function of $x\in[4,q+1]$ with $y=q+5-x$, is concave. Its minimum on that closed interval is one of the endpoints. At the endpoints the excess over $4(q+1)^2$ is respectively
$$
 k(k-1)(k^2+2k-1)>0,\qquad k^3+2k^2-k-3>0.
$$
Both inequalities hold for $k\ge3$. Consequently $x\le3$ or $y\le3$.

Expanding the eight possible endpoint families gives the following necessary square conditions; write $F_i(k)$ for the eight polynomials in the table.

| i | Parameter | $F_i(k)$ |
|---:|---|---|
|0| $x=0$ | $(k+1)(3k+4)(k^2+1)$ |
|1| $x=1$ | $(2k+3)(k^3+k^2+1)$ |
|2| $x=2$ | $k^4+3k^3+k^2-k+2$ |
|3| $x=3$ | $k^3+k^2-2k+1$ |
|4| $y=0$ | $4k^4+7k^3+10k^2+k-1$ |
|5| $y=1$ | $k(3k-1)(k^2+2k+2)$ |
|6| $y=2$ | $(2k-1)(k(k+1)^2-1)$ |
|7| $y=3$ | $k^4+k^3-2k^2-2k+2$ |

We next classify every integral square in this table for $k\ge3$, including arbitrarily large $k$.

## 2. Elementary exclusions

### Cases 2, 4, 7: between squares

In case 2 let $P=k^2+3k/2$. For $k\ge4$,
$$
 F_2-(P-1)^2=(k+2)(3k+2)/4>0,\qquad
 F_2-(P-1/2)^2=-(k^2-2k-7)/4<0.
$$
The interval $(P-1,P-1/2)$ contains no integer because $P\in\frac12\mathbb Z$. Both endpoints are positive, so $F_2$ is not an integral square. The only remaining $k\ge3$ is $k=3$, for which $F_2=170$.

In case 4 let $P=2k^2+7k/4$. For $k\ge6$,
$$
 F_4-(P+3/2)^2=(3k+2)(5k-26)/16>0,\qquad
 F_4-(P+7/4)^2=-(k^2+82k+65)/16<0.
$$
The interval $(P+3/2,P+7/4)$ contains no integer since $P\in\frac14\mathbb Z$. Direct calculation for $k=3,4,5$ gives $605,1635,3629$, respectively, none a square.

In case 7 let $P=k^2+k/2$. For $k\ge3$,
$$
 F_7-(P-3/2)^2=(k-1)(3k+1)/4>0,\qquad
 F_7-(P-1)^2=-(k^2+4k-4)/4<0.
$$
The interval $(P-3/2,P-1)$ contains no integer since $P\in\frac12\mathbb Z$. Hence no squares occur in case 7.

### Case 6: a congruence obstruction

The identity
$$
 8(u^3+u^2+1)=(2u+3)(4u^2-2u+3)-1
$$
shows that $2u+3$ and $u^3+u^2+1$ are coprime. Apply it with $u=-k-1$; the two factors of $F_6(k)$ are therefore positive and coprime. If $F_6(k)$ is a square then $2k-1$ is a square. An odd square is 1 modulo 8, so $k$ is odd. The second factor $k(k+1)^2-1$ is then 3 modulo 4, contradicting its being a square. Thus case 6 is impossible.

## 3. The elliptic-curve input

The following finite point data will be used. The first four rows are *complete integral x-coordinate lists*, stated by the LMFDB for the given curves. LMFDB's reviewed reliability statement explicitly records rigorous computation of rational elliptic-curve integral points with independently implemented Magma and SageMath algorithms and a comparison of their outputs [2]. For the fifth row, the same database's conductor-480 search table lists rank zero and a torsion group of order four; the entire rational group is already exhibited by the point at infinity, $(5,0)$, and $(15,\pm60)$. We do not infer completeness merely from a bounded search.

| Cremona label | LMFDB label | Equation $v^2=f(u)$ | All integral $u$ |
|---|---|---|---|
|124a1|124.a1|$u^3+u^2-2u+1$| $-2,0,1,2,12$ |
|248a1|248.a1|$u^3+u^2+1$| $-1,0,4$ |
|960m1|960.i4|$u^3+u^2+4u+30$| $-3,1$ |
|480f4|480.c4|$u^3-u^2+15u+225$| $-5,-3,0,5,11,15,45,85,600$ |
|480h4|480.h4|$u^3+u^2+15u-225$| $5,15$ |

These are prior arithmetic results, **not** new elliptic-curve computations claimed here. The contribution is their reduction from the shift-equivalence question. The supplied scripts independently check the exact scalar and matrix arithmetic, and give a SageMath proof-mode recipe for recomputation of these five finite lists without a database lookup. The recipe was not executed in the original research environment, which did not contain SageMath.

### Case 1

By the coprimality identity above, if $F_1(k)$ is a square, both positive factors are squares. From the integral point list on 248a1, the second factor is square for $k\ge3$ only at $k=4$. Then $2k+3=11$ is not a square. Thus no squares occur.

### Case 3

This is precisely the curve 124a1. Its integral x-coordinate list shows that $k=12$ is the sole $k\ge3$ for which $F_3(k)$ is a square, namely $43^2$.

### Cases 0 and 5

Let
$$
 Q(t)=t(3t+1)(t^2-2t+2).
$$
Then $F_0(k)=Q(k+1)$ and $F_5(k)=Q(-k)$. Suppose $Q(t)$ is a square and $t\ne0$. Since
$$
 \gcd(t,3t+1)=1,\qquad \gcd(t,t^2-2t+2)=\gcd(t,2),
$$
every odd prime dividing $|t|$ has even exponent in $|t|$. Hence $t=s w^2$ for an integer $w\ne0$ and $s\in\{1,2,-1,-2\}$.

For $t=-w^2$ write $k=w^2>0$. Dividing $F_5(k)$ by the square $w^2$ leaves $(3k-1)(k^2+2k+2)$. Since $k\equiv0,1,4\pmod8$, this product is respectively $6,2,6\pmod8$, none a square. The case $s=-1$ is excluded.

For the remaining three values of $s$, the square condition implies
$$
 z^2=s(3t^3-5t^2+4t+2)
$$
for some integer $z$: if $h^2=Q(t)=w^2 s(3t+1)(t^2-2t+2)$, then $w\mid h$ and one may take $z=h/w$. Now set $U=3st$, $V=3sz$. Multiplication and substitution give
$$
 V^2=U^3-5sU^2+12s^2U+18s^3.
$$
With $U=u+r$, where $r=2,3,-3$ for $s=1,2,-2$, respectively, one obtains exactly the following minimal models:
$$
\begin{array}{c|c|c}
s&r&V^2\\\hline
1&2&u^3+u^2+4u+30\\
2&3&u^3-u^2+15u+225\\
-2&-3&u^3+u^2+15u-225
\end{array}
$$
They are curves 960m1, 480f4, 480h4. For each listed integral $u$, impose the necessary conditions $t=(u+r)/(3s)\in\mathbb Z\setminus\{0\}$ and $t/s$ a positive integer square.

* $s=1$: only $u=1$ passes, with $t=1$.
* $s=2$: only $u=45$ passes, with $t=8$.
* $s=-2$: only $u=15$ passes, with $t=-2$.

For $F_0(k)$ and $k\ge3$ one has $t=k+1\ge4$, hence only $t=8$, or $k=7$. For $F_5(k)$ one has $t=-k\le-3$, and none of the three values qualifies. Direct substitution shows $Q(8)=10000=100^2$.

Combining all eight cases proves that the necessary discriminant condition permits only $k=7,x=0,y=61$ or $k=12,x=3,y=158$.

## 4. Sufficiency, explicit witnesses, and minimality

For $k=7$, take
$$
 R=\begin{pmatrix}1&16\\2&7\end{pmatrix},\qquad
 S=\begin{pmatrix}49&1712\\214&7\end{pmatrix}.
$$
For $k=12$, take
$$
 R=\begin{pmatrix}1&91\\7&12\end{pmatrix},\qquad
 S=\begin{pmatrix}612&3523\\271&51\end{pmatrix}.
$$
All entries are strictly positive, and direct integer multiplication verifies all four lag-four equations. The $R$ matrices agree with Jeandel's previously reported witnesses; the fully explicit $S$ matrices and exact checks are included for reproducibility. This proves the stated if-and-only-if result for $k>2$.

In fact, all solutions in the scalar parametrization $(a,b,c,d)$ are
$$
\begin{array}{c|c}
k& (a,b,c,d)\\\hline
7&(1,2,7,214),\quad(7,214,1,2)\\
12&(1,7,51,271),\quad(51,271,1,7).
\end{array}
$$
To see completeness of these four ordered pairs, the relevant $X,Y$ values are $7,428$ and $51,1897$, respectively. The unordered pairs ${Z,W}$ are ${14,214}$ and ${271,357}$. For each ordered assignment, $a$ is a positive divisor of $gcd(X,Z)$, with $c=X/a$, $d=Z/a$, and $b=Wa/X$; checking these small divisors gives just the four tuples shown.

Finally, a shift equivalence of lag $l\le4$ extends to one of lag four by replacing $S$ with $SA_k^{4-l}$. Thus no lag less than four occurs for any other $k>2$. For $k=7,12$, check lags $l=1,2,3$ as follows. Write $A_k^l$ as the matrix with diagonal $u_l$ and off-diagonals $(k+1)v_l,kv_l$, where
$$
 (u_1,v_1)=(1,1),\quad (u_2,v_2)=(1+q,2),\quad (u_3,v_3)=(1+3q,q+3).
$$
The same modular argument gives $x+y=(u_l-1)/q-1$, and $v_l^2-4XY$ must be a nonnegative square. At lag one the right-hand sum is $-1$, impossible. At lag two $x=y=0$, so $v_l^2-4XY=4-4k<0$. At lag three only $x=0,1,2$ need be tested, none gives a square at $k=7$ or $12$. This last finite check is also replayed by the supplied exact program. Consequently the least positive shift-equivalence lag is exactly four for those two parameters.

## 5. Interpretation and limitations

This settles the short-lag exception conjecture stated in Section 2.1 of Jeandel (2026). It explains arithmetically why no other parameter yields a lag-four shift equivalence, but does not prove that a short-lag relation is sufficient for a short strong-shift-equivalence path, nor that there are no longer paths. The general Baker conjecture, including $k=11$, is not settled by this note. Independently of the all-height proof, our standard-library script found no additional permitted discriminants in an exact scan of $3\le k\le1,000,000$, with precisely the two known exceptions retained. That scan is a sanity check only; the all-height argument uses the published rigorous point data and elementary reductions above.

## References

1. E. Jeandel, *Combinatorial Search for Strong Shift Equivalence*, arXiv:2609.03567v1 (3 September 2026), Section 2.1, pp. 4–5. https://arxiv.org/abs/2609.03567
2. The LMFDB collaborative database, *Reliability of elliptic curve data over Q* (reviewed; integral points section), https://www.lmfdb.org/knowledge/show/rcs.rigor.ec.q , accessed 24 December 2026. Individual curve data: https://www.lmfdb.org/EllipticCurve/Q/124a1/ ; https://www.lmfdb.org/EllipticCurve/Q/248a1/ ; https://www.lmfdb.org/EllipticCurve/Q/960m1/ ; https://www.lmfdb.org/EllipticCurve/Q/480f4/ ; conductor-480 listing https://www.lmfdb.org/EllipticCurve/Q/480/ (row 480.h4).
3. J. E. Cremona, *Algorithms for Modular Elliptic Curves*, second edition, Cambridge University Press, 1997, Table 7; see also *Elliptic Curve Data*, https://johncremona.github.io/ecdata/ . Cross-checkable x-lists: https://github.com/JohnCremona/ecdata/tree/master/intpts . The LMFDB's separately documented rigorous computation, rather than any assertion of completeness from a brute-force search, is the input used in this proof.
4. SageMath, documentation of `EllipticCurve.integral_points`, https://doc.sagemath.org/html/en/reference/arithmetic_curves/sage/schemes/elliptic_curves/ell_rational_field.html .
5. H. Cohen, *Number Theory, Volume I: Tools and Diophantine Equations*, Springer, 2007; the algorithm underlying SageMath's integral-point routine.

**Disclosure.** The reduction and this note were developed by an AI research assistant. Neither a human referee nor the original author has evaluated the manuscript. The original arithmetic point data are explicitly credited. No priority claim beyond resolving the quoted prior open observation is made; an exhaustive literature search has not been established.
