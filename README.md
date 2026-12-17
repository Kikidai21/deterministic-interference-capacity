# Computability of Capacity Regions of Deterministic Interference Channels

Research announcement · Manuscript snapshot 2026-12-17

This release contains abstracts and selected theorem statements from two manuscripts, together with signed RFC 3161 responses for the manuscript PDFs. The proofs and full manuscripts remain private.

## Model

Two independent uniform private messages are transmitted over a finite, deterministic, memoryless two-user interference channel without feedback. The Shannon capacity region $\mathcal C$ is the closure of rates achievable with vanishing average probability that either decoder errs. Rates are in bits per channel use.

## Part I · Sharp Approximation Bounds and Limits of Single-Letter Formulas

### Abstract

How accurately can an algorithm estimate a weighted sum of rates when it knows the sum capacity and has an optimal code? For a class of one-sided channels, we determine the optimal error scale even when the estimator chooses the weight. We also study outer bounds when the algorithm knows in advance that the individual and sum constraints leave a strict gap. For every uniform sequence of effective compact outer bounds, some channels force every stage to retain the entire bounding polygon. From the program generating the bounds, one can compute a positive lower bound on the fraction of the polygon outside capacity. This limits uniform single-letter characterizations under explicit effectiveness assumptions.

### Setting for Theorems 1 and 3

A selector has a simple, regular, $Q$-uniform hypergraph with $Q$ vertex classes, each meeting every edge once. Sender one selects an edge and a permitted ordering of it. Receiver one sees the edge. Sender two selects a position and receiver two sees the vertex at that position. All permitted orders are listed in the channel table.

Let $Q=2^m$ with integer $m\ge 1$. The edge count is a power of two. There are at most $Q^2$ edges, $Q^{5/3}$ vertices and $Q^{4/3}$ permitted orders per edge. The input includes the integer sum capacity $C$ and a one-use zero-error code attaining it. Write $A_0$ for the binary logarithm of the edge count and define

$$
s_W(t)=\max_{(R_1,R_2)\in\mathcal C(W)}(R_1+tR_2),\qquad
L_W(t)=(1-t)A_0+tC,\qquad w(t)=\min(t,1-t).
$$

### Theorem 1 · Optimal error scale

Suppose a deterministic algorithm always returns rational numbers $0<t<1$, $v$ and $e\ge 0$ satisfying $|s_W(t)-v|\le e$. The algorithm may choose the weight and take an additional integer parameter $j\ge 0$. From the algorithm one can compute a positive rational $c$, an integer $m_0$ and a family of promised inputs $W_m$ such that for every $m\ge m_0$ and every $j$,

$$
s_{W_m}(t)+2cm\,w(t)\le L_{W_m}(t)\le v+e,\qquad e\ge cm\,w(t).
$$

Conversely, at any prescribed rational weight $0<t<1$, a uniform estimator on the whole class achieves $e\le mt(1-t)/2$.

### Theorem 3 · Limits of effective compact formulas

An effective compact formula represents a region as the image under a computable continuous map of a nonempty effectively closed subset of an effectively compact space. Uniformity requires generating the description from the input.

Consider the polygon

$$
\Pi_W=\{(R_1,R_2)\in\mathbb R_{\ge 0}^2:R_1\le A_0,\ R_2\le m,\ R_1+R_2\le C\}.
$$

Under the **strict promise**, the supplied code attains $(C-m,m)$ and the input is guaranteed to satisfy $P=(A_0,C-A_0)\notin\mathcal C(W)$. No numerical lower bound on the gap is supplied.

Theorem 1 continues to hold under this promise. Even on this restricted class, no uniform effective compact formula gives the capacity region. This excludes single-letter descriptions with computable continuous rate maps, effectively closed information constraints and computably bounded auxiliary alphabets and block lengths.

Suppose a uniform procedure on the restricted class produces effective compact outer regions $\mathcal O_j(W)$, or effective compact upper bounds $M_j$ on $s_W(t_j)$ at rational weights $0<t_j<1$ of its choice, or both. There is a family satisfying the strict promise on which, for all sufficiently large $m$ and every $j\ge 0$, the respective outputs satisfy

$$
\Pi_W\subseteq\mathcal O_j(W),\qquad M_j\ge L_W(t_j).
$$

The family and a positive rational $c$ can be computed from the procedure. The same family satisfies $L_W(t)-s_W(t)\ge 2cm\,w(t)$ for every $0<t<1$. With Hausdorff and point-to-set distances taken in the maximum norm,

$$
d_H(\Pi_W,\mathcal C(W))=d(P,\mathcal C(W))\ge 2cm/3,\qquad
\operatorname{area}(\Pi_W\setminus\mathcal C(W))\ge 2c^2m^2.
$$

## Part II · A Noncomputable Han–Kobayashi Threshold and Approximation in Every Direction

### Abstract

For a channel with a known integer sum capacity, a noncomputable critical weight separates one-letter exactness from failure at every finite Han–Kobayashi order. We determine the full capacity region and how much of the critical face each order attains. On another fixed channel, every computable order budget eventually misses any prescribed effectively vanishing tolerance simultaneously in all positive directions, with loss normalized by the smaller weight. We give the exact range of minimum normalized losses at each vertex estimation error. We also prescribe the computational degrees of weighted sums, exhibit a strictly concave boundary arc and classify the possible sets of exact orders.

### Theorem 1 · One table, varying direction

Let $\mathcal I_1$ be the union, over independent inputs, of the rectangles $0\le R_i\le I(X_i;Y_i)$ for $i=1,2$. Write $h(\lambda)$ for the maximum of $\lambda R_1+R_2$ over $\mathcal C$, and $h_n(\lambda)$ for the maximum over the normalized Han–Kobayashi region on $n$ uses with coded time sharing.

From an enumerator of any computably enumerable set $S$, one can construct a single finite two-sided deterministic channel $G$ with the following properties.

- The sum capacity is a known integer $2+J$. Only $(2,J)$ maximizes the sum, and a one-use code attains it without error.
- There are computable $x,y,a$ and a real $b'$ such that, with $M=(x,y)$ and $H=(x+a,b')$, the entire region and its high-weight support satisfy

$$
\mathcal C(G)=\operatorname{conv}(\mathcal I_1(G)\cup\{H\}),\qquad
h(\lambda)=\max\{\lambda x+y,\lambda(x+a)+b'\}\quad(\lambda\ge 3/2).
$$

- The weight $\lambda_c=(y-b')/a$ lies in $(3/2,2)$ and exposes the segment $[M,H]$. The region in Hausdorff distance, $b'$, $\lambda_c$, $h(2)$ and the largest symmetric rate each have the Turing degree of $S$.
- If $S$ is infinite, then for every integer $n\ge 1$ and real $\lambda\ge 0$,

$$
h_n(\lambda)=h(\lambda)\quad\Longleftrightarrow\quad\lambda\le\lambda_c.
$$

In that case no finite order attains the largest symmetric rate.

### Theorem 2 · Sum-capacity degrees

Every computably enumerable Turing degree occurs as the degree of the sum capacity of a single finite deterministic selector. For each such degree, a selector has a pentagonal region of that degree with upper vertices $(a',k)$ and $(a,z)$, where $0 < a' < a$, $0 < z < k$, and $(k-z)/(a-a')$ lies in $(0,1)$. Here $a,a',k$ are computable, $z$ has the prescribed degree and $(a,z)$ uniquely maximizes the sum. Conversely, the sum capacity of every finite deterministic interference channel has the degree of a computably enumerable set.

### Theorem 3 · Exact loss range and simultaneous approximation

For a nonempty compact rate set $K$, let $H_K(t)$ be the maximum of $tx+(1-t)y$ over $(x,y)\in K$. Write $\sigma(t)=\min(t,1-t)$. A nonnegative tolerance sequence $\varepsilon_j$ is effectively null if a computable $M(i)$ guarantees $\varepsilon_j\le 2^{-i}$ for all $j\ge M(i)$.

For the parameters in Theorem 2 there is a finite channel whose region $Q$ is the downward closure in the nonnegative quadrant of the convex hull of $(A,B),(D,D),(B,A)$, where $A=a+k$, $B=a'+z$ and $D=a+z$. For every computable $t\in(0,1)$, $H_Q(t)$ has the degree of $z$. Put $u=A-D$, $v=D-B$, $d=v-u$ and $\alpha=u/(u+v)$. For nonempty compact $K\subseteq Q$ define

$$
g_t(q)=\min\left\{q-a,\frac{q-(1-\sigma(t))A}{\sigma(t)}-a'\right\},\qquad
E(K)=z-\max_{1/4\le t\le 3/4}g_t(H_K(t)).
$$

$$
L(K)=\min_{0 < t < 1}\frac{H_Q(t)-H_K(t)}{\sigma(t)}.
$$

The attainable pairs $(e,\ell)=(E(K),L(K))$ are exactly those with $0\le e\le A+B$ and

$$
e+d\min\left\{1,\frac{\max(0,e-B)}{u}\right\}
\le\ell\le e+\min\left\{d,\frac{ve}{u+e}\right\}.
$$

Every pair is attained both by a singleton and by its downward closure.

For one choice of $z$ of halting degree, let $K_j\subseteq Q$ be any sequence of nonempty compact sets such that $H_{K_j}(t) < r$ is uniformly recognizable in $j$ and rational $t\in[0,1]$, $r$. For every effectively null tolerance, $L(K_j)>\varepsilon_j$ for all sufficiently large $j$.

In particular, for every total computable order budget $N(j)\ge 1$, eventually the following inequality holds simultaneously for every real $\lambda>0$. Here the support functions refer to this channel.

$$
h(\lambda)-\max_{1\le n\le N(j)}h_n(\lambda)>\min(1,\lambda)\varepsilon_j.
$$

### Corollary 4 · Optimal linear comparison

For each fixed $Q$, the best linear bounds are $E(K)\le L(K)\le E(K)/\alpha$. If $E(K)>0$, then $L(K) < E(K)/\alpha < 4E(K)$.

### Theorem 5 · Three ranges of weights

For any two computably enumerable Turing degrees $d_1,d_2$, there is a fixed channel and there are breakpoints $0<L<1<R$ such that for every computable $\lambda>0$, the degree of $h(\lambda)$ is $d_2$ below $L$, the join $d_1\vee d_2$ on $[L,R]$, and $d_1$ above $R$. The region, sum capacity and largest symmetric rate all have the join degree.

### Theorem 6 · A curved boundary of prescribed degree

For every computably enumerable degree, there is a finite channel on which the unique optimizer for $\lambda\ge 1$ traces a strictly concave arc. The region, sum capacity, largest symmetric rate and $h(\lambda)$ at every computable $\lambda\ge 1$ all have the prescribed degree.

### Theorem 10 · Finite-order coverage of the critical face

Write $\mathcal H_n$ for the normalized order-$n$ Han–Kobayashi region with coded time sharing. For $G$ in Theorem 1, let $r_n$ be the largest $m\le n$ with $\mathcal H_m(G)=\mathcal C(G)$, or zero if none exists. Then

$$
\mathcal H_n(G)\cap[M,H]=\{M+t(H-M):0\le t\le r_n/n\}.
$$

For each $\lambda>\lambda_c$, the orders attaining $h(\lambda)$ are exactly those attaining the whole region.

### Theorem 18 · Exact orders across channels

A set of positive integers, possibly empty, occurs as the set of Han–Kobayashi orders attaining sum capacity if and only if it is closed under addition. The same criterion holds for orders attaining the entire region.

Even given the channel table and the correct integer sum capacity, it is undecidable whether any finite order attains that sum. Even given the table and the correct region as an integer polygon, it is undecidable whether any finite order attains that region. In each problem, when an exact order exists, no computable function of the table size bounds the least such order across all instances.

## Signed timestamps for the manuscript PDFs

| Manuscript | Sectigo response | Signed time (UTC) |
| --- | --- | --- |
| Part I | [Part-I.tsr](Part-I.tsr) | 2026-12-17 14:06:59 |
| Part II | [Part-II.tsr](Part-II.tsr) | 2026-12-17 15:53:33 |

Each response binds the SHA-256 digest of a private manuscript PDF. The responses do not timestamp this README or establish authorship, priority or correctness. Comparing the statements here with the timestamped manuscripts requires access to the original PDFs.

To inspect the responses and verify the signed digests with OpenSSL 3, obtain the USERTrust RSA Certification Authority root independently from a trusted certificate store and export it as `USERTrust-RSA.pem`. Its SHA-256 certificate fingerprint is `e793c9b02fd8aa13e21c31228accb08119643b749c898964b1746d46c3d4cbd2`. The following commands check the signature and certificate chain at each signed time. They do not check revocation status.

~~~sh
openssl ts -reply -in Part-I.tsr -text
openssl ts -reply -in Part-II.tsr -text
openssl ts -verify -in Part-I.tsr -digest 871d66e331c83b46246aac471dd8f21a3a5b6fd6f210be00294860b1fee7f3f3 -CAfile USERTrust-RSA.pem -attime 1797516419
openssl ts -verify -in Part-II.tsr -digest f5a296f8f2c0430f6701637e86940fcf889437480a2a6f0abd3242dd868ae4d6 -CAfile USERTrust-RSA.pem -attime 1797522813
~~~

With access to an original PDF, replace the corresponding `-digest` argument and hex value with `-data Part-I.pdf` or `-data Part-II.pdf` to check the file directly.
