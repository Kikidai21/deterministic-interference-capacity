# Computability of Capacity Regions of Deterministic Interference Channels

Research announcement · Manuscript snapshot 2026-12-17

This release contains abstracts and selected theorem statements from two manuscripts, together with signed RFC 3161 responses for the manuscript PDFs. The proofs and full manuscripts remain private.

## Model

Two independent uniform private messages are transmitted over a finite, deterministic, memoryless two-user interference channel without feedback. The Shannon capacity region $\mathcal C$ is the closure of rates achievable with vanishing average probability that either decoder errs. Rates are in bits per channel use.

## Part I · Sharp Approximation Bounds and Limits of Single-Letter Formulas

### Abstract

How accurately can an algorithm estimate a weighted sum of rates when it knows the sum capacity and has an optimal code? For a class of one-sided channels, we determine the optimal error scale even when the estimator chooses the weight. We also study outer bounds when the algorithm knows in advance that the individual and sum constraints leave a strict gap. For every uniform sequence of effective compact outer bounds, some channels force every stage to retain the entire bounding polygon. A positive fraction of that polygon lies outside capacity. This limits uniform single-letter characterizations under explicit effectiveness assumptions.

### Setting for Theorems 1 and 3

A selector has a simple, regular, $Q$-uniform hypergraph with $Q$ vertex classes, each meeting every edge once. Sender one selects an edge and a permitted ordering of it. Receiver one sees the edge. Sender two selects a position and receiver two sees the vertex at that position. All permitted orders are listed in the channel table.

Let $Q=2^m$ with integer $m\ge 1$. The edge count is a power of two. There are at most $Q^2$ edges, $Q^{5/3}$ vertices and $Q^{4/3}$ permitted orders per edge. The input includes the integer sum capacity $C$ and a one-use zero-error code attaining it. Write $A_0$ for the binary logarithm of the edge count and define

$$
s_W(t)=\max_{(R_1,R_2)\in\mathcal C(W)}(R_1+tR_2),\qquad
L_W(t)=(1-t)A_0+tC,\qquad w(t)=\min(t,1-t).
$$

### Theorem 1 · Optimal error scale

Suppose a deterministic algorithm always returns rational numbers $0<t<1$, $v$ and $e\ge 0$ satisfying $|s_W(t)-v|\le e$. The algorithm may choose the weight and take an additional integer parameter $j\ge 0$. For each such algorithm there exist $c>0$, an integer $m_0$ and a family of promised inputs $W_m$ such that for every $m\ge m_0$ and every $j$,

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

Even on this restricted class, no uniform effective compact formula gives the capacity region. This excludes single-letter descriptions with effectively closed information constraints and computably bounded auxiliary alphabets and block lengths.

Suppose a uniform procedure on the restricted class produces effective compact outer regions $\mathcal O_j(W)$, or effective compact upper bounds $M_j$ on $s_W(t_j)$ at rational weights $0<t_j<1$ of its choice, or both. There is a family satisfying the strict promise on which, for all sufficiently large $m$ and every $j\ge 0$, the respective outputs satisfy

$$
\Pi_W\subseteq\mathcal O_j(W),\qquad M_j\ge L_W(t_j).
$$

For a constant $c>0$ depending only on the procedure, the same family satisfies $L_W(t)-s_W(t)\ge 2cm\,w(t)$ for every $0<t<1$. With Hausdorff and point-to-set distances taken in the maximum norm,

$$
d_H(\Pi_W,\mathcal C(W))=d(P,\mathcal C(W))\ge 2cm/3,\qquad
\operatorname{area}(\Pi_W\setminus\mathcal C(W))\ge 2c^2m^2.
$$

## Part II · Exact Capacity Regions and a Noncomputable Han–Kobayashi Threshold

### Abstract

A finite two-sided deterministic channel can have a known integer sum capacity with a unique one-use maximizer while its largest symmetric rate has the Turing degree of the halting problem. We give the entire capacity region for a family of such channels. One additional point suffices beyond the private single-letter region. A critical weight separates directions where one letter is exact from directions where every finite Han–Kobayashi order falls short. We also characterize the computability degrees of sum capacities for finite deterministic interference channels.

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

### Sum-capacity degrees

Every computably enumerable Turing degree occurs as the degree of the sum capacity of a single finite deterministic selector. Such a selector can have a pentagonal capacity region of that same degree. Conversely, the sum capacity of every finite deterministic interference channel has the degree of a computably enumerable set.

## Signed timestamps for the manuscript PDFs

| Manuscript | Sectigo response | Signed time (UTC) |
| --- | --- | --- |
| Part I | [Part-I.tsr](Part-I.tsr) | 2026-12-17 13:53:45 |
| Part II | [Part-II.tsr](Part-II.tsr) | 2026-12-17 12:20:35 |

Each response binds the SHA-256 digest of a private manuscript PDF. The responses do not timestamp this README or establish authorship, priority or correctness. Comparing the statements here with the timestamped manuscripts requires access to the original PDFs.

To inspect the responses and verify the signed digests with OpenSSL 3, obtain the USERTrust RSA Certification Authority root independently from a trusted certificate store and export it as `USERTrust-RSA.pem`. Its SHA-256 certificate fingerprint is `e793c9b02fd8aa13e21c31228accb08119643b749c898964b1746d46c3d4cbd2`. The following commands check the signature and certificate chain at each signed time. They do not check revocation status.

~~~sh
openssl ts -reply -in Part-I.tsr -text
openssl ts -reply -in Part-II.tsr -text
openssl ts -verify -in Part-I.tsr -digest 6a20b8b3fe1ad04ae017fb0372b61adaf01799ce3929d22d26758767279a16f9 -CAfile USERTrust-RSA.pem -attime 1797515625
openssl ts -verify -in Part-II.tsr -digest 91d843ee33ec5389a632b17b2ce88ef0ea2eb1ba3ebdf0f33913945d896ea395 -CAfile USERTrust-RSA.pem -attime 1797510035
~~~

With access to an original PDF, replace the corresponding `-digest` argument and hex value with `-data Part-I.pdf` or `-data Part-II.pdf` to check the file directly.
