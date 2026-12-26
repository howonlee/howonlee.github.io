Butlerian Note: All the LaTeX and the visualizations were done by LLM. All the writing was done by me. I thought up all the ideas manually, also.

# Introduction

There is a naivety that people often get caught up in when they see the edifice of quantum computing: "What if we could just do quantum computing for a subset of the overall problem when dealing with problems and just do classical computing for the rest?"

In fact, that is already baked into the notion of quantum computing in the first place. Why? 4000 classical bits of memory is so cheap that it's impossible to actually buy as few as 4000 bits: you are forced to buy 2 GB and then to do the division to find how enormously cheap 4000 bits. Boggles the mind.

4000 quality, entangling, error-corrected, non-adiabatic quantum bits is beyond the current capability of the human race. Perhaps if a world-power nation-state decided to devote 5% of its GDP to it for a decade. Perhaps. So every quantum algorithm of note has its classical section and its quantum core.

So what is the core, ineluctable thing that needs to be done by a quantum system for the most serious quantum problems (that of finding hidden abelian subgroups, chief among them the hidden abelian subgroup of integer factorizations of large semiprime integers)? Period finding. Given a $f(x)$, find $T$ such that $f(x) = f(x + T)$. Trivial when you are allowed to take $O(T)$ computation, but Shor's algorithm doesn't. It takes $polylog(T)$, much, much faster. This, and only this, is the quantum magic, the light on the face of the deep.

There is a sort of sleight of hand when folks prove the separation between $BPP$ and $BQP$ where the definition of the computation needed to make the separation depends upon the computation itself being a black box. But the grand *thing* we care about computing the period of in $BQP$ with Shor's algorithm is modular exponentiation, which is very white-box. Ordinary folks implement modular exponentiation all the time. Montgomery's algorithm shows that even the fine details of the implementation matter in practical cases, even.

We present a general $polylog(T)$ algorithm in $BPP$ for period finding for white-box functions with low tensor rank and treewidth by a definition we will give. We conjecture but do not prove that modular exponentiation can be represented in low tensor rank and treewidth.

# Background and Definitions

## Definition: Tensor Rank

What we mean by tensor rank is the following.

Consider any discrete multivariate function $f: \{0, 1\}^n \to \mathbb{C}$. You can rewrite it to be an order-n tensor $F \in \mathbb{C}^{2 \times 2 \times \cdots \times 2}$, by taking each input variable and assigning it a tensor index of its own:

$$F_{x_1 x_2 \cdots x_n} = f(x_1, x_2, \ldots, x_n).$$

Call each independent index a _leg_. So this $F$ has $n$ legs, for each input bit $x_i$. Each $x_i$ is either 0 or 1, so each leg has dimension 2. A vector has one leg (the index), a matrix has two (row and column indices), an order-$n$ tensor has $n$. Tensor-network folks draw these as lines extending from a node representing the tensor.

A _rank-one tensor_ is a nonzero tensor that can be written as a tensor _product_ of vectors, one for each leg:

$$F = u^{(1)} \otimes u^{(2)} \otimes \cdots \otimes u^{(n)}$$

where each $u^{(i)} \in \mathbb{C}^2$.

In terms of individual entries in the function, that means that,

$$F_{x_1 x_2 \cdots x_n} = u_{x_1}^{(1)} u_{x_2}^{(2)} \cdots u_{x_n}^{(n)}$$

or that a rank-one tensor corresponds to a _fully separable function_, where the dependence upon inputs variables factorizes into a product of functions of individual bits.

There are a lot of tensor rank _decompositions_. A tensor rank decomposition (like the CANDECOMP one, or the PARAFAC one, or a lot of other applied math thingies) write any tensor as as a sum of rank-one tensors, $U$ here:

$$F_{x_1 \cdots x_n} = \sum_{r=1}^{R} \lambda_r \prod_{i=1}^{n} U^{(i)}_{r,\, x_i},$$

where each $U^{(i)} \in \mathbb{C}^{2 \times R}$ is a factor matrix acting on leg $i$, and the $\lambda_r$ are scalar weights. The _tensor rank_ of a function is the minimal $R$ of that function:

$$\operatorname{rank}_\otimes(f) = \min \left\{ R \;:\; F = \sum_{r=1}^{R} \lambda_r\, U^{(1)}_r \otimes U^{(2)}_r \otimes \cdots \otimes U^{(n)}_r \right\}.$$

## Tensor Contractions

A _tensor contraction_ is a generalization over the dot product, matrix multiplication, and a lot of other such prospective operations over tensors (recall a vector is a tensor, and so is a matrix, etc). The generalization consists of the operation of summing over one or more shared indices of two tensors. In the language of tensor networks (introduced later), this corresponds to connecting their legs.

What does that mean? Take as initial example the dot product of two real vectors. It is a contraction over a single leg of two trivial tensors (the vectors).

$$c = \sum_i a_i b_i$$

Matrix multiplication is also a contraction over a single leg, of two order-2 tensors (the matrices)

$$C_{ik} = \sum_j A_{ij} B_{jk}$$

In both cases, the contracted index disappears from the result, while the remaining indices become the legs of the resulting tensor.

#### What does contraction mean for us?

Suppose we have two functions $f,g:\{0,1\}^n \to \mathbb{C}$ represented by tensors $F$ and $G$. Contracting all $n$ corresponding legs gives the scalar

$$ \sum_{x_1,\ldots,x_n} F_{x_1\cdots x_n}G_{x_1\cdots x_n} = \sum_{x\in\{0,1\}^n} f(x)g(x)$$

Computing this sum directly requires iterating over all \(2^n\) possible inputs.

However, suppose both tensors admit rank-\(R\) decompositions:

$$ F_{x_1\cdots x_n} = \sum_{r=1}^R \lambda_r \prod_{i=1}^n U^{(i)}_{x_i,r} $$

$$ G_{x_1\cdots x_n} = \sum_{s=1}^R \mu_s \prod_{i=1}^n V^{(i)}_{x_i,s}$$

Substituting these decompositions and exchanging the order of summation gives

$$ \begin{aligned} \sum_x f(x)g(x) &= \sum_{r=1}^R \sum_{s=1}^R \lambda_r\mu_s \sum_{x_1,\ldots,x_n} \prod_{i=1}^n U^{(i)}_{x_i,r}V^{(i)}_{x_i,s} \\[6pt] &= \sum_{r=1}^R \sum_{s=1}^R \lambda_r\mu_s \prod_{i=1}^n \underbrace{ \left( \sum_{x_i=0}^1 U^{(i)}_{x_i,r}V^{(i)}_{x_i,s} \right) }_{\text{contraction over leg } i}. \end{aligned} $$

The main thing is that if you have them in a low-rank compressed representation, for each _pair_ of rank-one terms, the sum over _exponentially_ many inputs factorizes into a product of $n$ independent sums over individual bits.

Each individual sum costs $O(1)$, there are $n$ legs, and there are $R^2$ pairs of rank-one terms. The total computational cost is therefore $O(nR^2)$.

So that is why we care about the details of the contraction. If we have the tensor contractions done right, we can compute quantities very efficiently. Evaluating a function goes in $O(nR)$, summing over all its inputs costs the _same_, computing an inner product is basically just a contraction and therefore $O(nR^2)$, and computing the squared Euclidean norm, being itself an inner product, is also $O(nR^2)$. These costs assume that the low-rank decompositions are already available.

## Definition: Tensor Network, Treewidth

The functions we care about are generally not rank-one. Therefore, to get that computational benefit, we think of functions built out of small factors which share legs. A tensor network is a _graphical_ (network-based) representation of a factorization of $F$ into small tensors glued along shared legs.

Some important tensor networks:

- the _chain_: $f(x_1,\ldots,x_n) = g_1(x_1,x_2)\, g_2(x_2,x_3)\cdots g_{n-1}(x_{n-1},x_n)$, each factor touching two neighboring legs;
- the _hub_: $f(x_1,\ldots,x_n) = \sum_y g_1(x_1,y)\cdots g_n(x_n,y)$, one shared leg running through every factor.

A leg that is shared — summed over, neither an input nor an output — is called a **bond**, and the number of values a bond takes is its **bond dimension**, written $\chi$. Input legs keep their own dimensions ($2$ for bits, $p_i$ for the residues of the next section).

Given such a factorization, build a graph $G(f)$: one vertex per leg; for every factor, join all the legs that factor touches into a little clique. The chain is a chain of triangles; the hub is a star.

Now, to compute anything at all with $f$ — a value, a sum, a contraction — the factors must be combined, and combined in *some order*. At any moment of that order, some legs are finished (summed away, dead) and some are still wanted by factors not yet absorbed. The still-wanted ones are the **frontier**. The frontier is not free: you are holding an intermediate tensor with one leg per frontier member, and its number of entries is the product of those legs' dimensions. A schedule that lets the frontier grow to $k$ legs of dimension $\chi$ is holding $\chi^k$ numbers. The only question that matters is: what is the smallest peak frontier any schedule can get away with?

**Definition.** The **treewidth** of $G$ is the size of the largest frontier that cannot be avoided when flattening $G$ down to a tree, minus one:

$$\operatorname{tw}(G) = \min_{\text{tree decompositions } \mathcal{T}} \max_{\text{bags } B \in \mathcal{T}} \big(|B| - 1\big),$$

where a **tree decomposition** covers $G$ with **bags** (sets of vertices) arranged in a tree, subject to three rules, each with a plain meaning:

1. every vertex is in some bag — no leg gets dropped;
2. every edge sits inside some bag — the legs of any factor are alive together at some moment, or the factor could never be applied;
3. for every vertex, the bags containing it form a connected subtree — a leg, once born, stays alive continuously until it dies; it cannot vanish and come back.

The bridge between the two halves of the definition is: **the bags are the frontiers.** Run any contraction schedule and write down, at each moment, the set of legs being held; those sets, in schedule order, form a tree decomposition — and conversely, any tree decomposition hands you a schedule whose frontier never exceeds a bag. The minus one is bookkeeping: it makes a single isolated leg have treewidth $0$ and a chain of pairs have treewidth $1$. (The same number is called the *induced width* in the variable-elimination literature, where it governs database joins and probabilistic inference — an old friend under many names.)

Examples, in ascending order of pain:

| structure | graph $G(f)$ | treewidth | contraction cost |
|---|---|---|---|
| rank-1 (fully separable) | no edges at all | $0$ | $O(n)$ |
| CP rank $R$ (the decomposition above) | star: hub leg joined to every input leg | $1$ | $O(nR^2)$ |
| chain of factors, bond $\chi$ | chain of triangles | $2$ | $O(n\,\chi^{w+1}) = O(n\chi^3)$ |
| general network, bond $\chi$ | — | $w$ | $O(n\,\chi^{w+1})$ |
| $n\times n$ grid of couplings | grid | $n$ | exponential — hopeless |

#### What does treewidth mean for us?

The same peeling argument as before, with the frontier taking over the role $R$ played. Eliminate legs one at a time: pick a live leg, multiply together every factor still touching it, sum over it, and replace those factors with the product (whose remaining legs — the eliminated leg's neighbors — become all-to-all connected). If the frontier never exceeds $w+1$ legs:

- each step holds at most $w+1$ legs and costs at most the product of their dimensions — at most $\chi^{w+1}$, with the small input-leg dimensions swallowed into $\chi$;
- there are $n$ steps.

Total: $O(n \cdot \chi^{w+1})$ — the general shape behind every row of the table. Check the rows against it: rank-1 has no bonds and an empty frontier, $O(n)$; the CP hub keeps one bond of dimension $R$ alive the whole time, and pairing two such functions (an inner product) keeps two, giving $R^{w+1} = R^2$ — the $O(nR^2)$ of the previous section again; the chain holds two bonds and one input leg, $w+1 = 3$.

And the moral, which is why the algorithm below demands *both* parameters: **CP rank alone does not capture all efficient contraction structures.** A function can be a nightmare as a CP sum ($R$ astronomical) and a pleasure as a chain ($\chi$ small, $w = 2$). The rank story does not know this. The treewidth story is the one that does.

---

# The Representation

The Background hands us a language for functions on bits: legs of dimension 2. Our functions live on $\mathbb{Z}_N$. The pipeline below uses three more pieces of vocabulary — the coordinate system, the family of compact objects, and the four primitives — so they are fixed here, before the algorithm. Nothing later uses anything else.

### The coordinate system: CRT coordinates

We get to choose the domain. We choose $N = p_1 p_2 \cdots p_n$, a product of distinct primes, each small, all known. The moduli are ours — chosen, known, and small.

The Chinese remainder theorem says the map $x \mapsto (x \bmod p_1, \ldots, x \bmod p_n)$ is a bijection between $\mathbb{Z}_N$ and the product $\mathbb{Z}_{p_1} \times \cdots \times \mathbb{Z}_{p_n}$. So a function $f: \mathbb{Z}_N \to \mathbb{C}$ is exactly an order-$n$ tensor with legs of dimensions $p_1, \ldots, p_n$ — the Background construction verbatim, with leg dimension $p_i$ in place of 2. The coordinates of a point $x$ are its residues; the CRT identifies the tuple with $x$.

Two facts about these coordinates do all the work later, so they are stated here and proved here.

**Addition is coordinatewise.** $(x + d) \bmod p_i = ((x \bmod p_i) + d) \bmod p_i$. That is all. It is the reason shifts will act in place.

**Characters factor per leg.** For $s \in \mathbb{Z}_N$, let $y_i = (N/p_i)^{-1} \bmod p_i$ and $s_i = s\,y_i \bmod p_i$. Then

$$e^{-2\pi i s x / N} \;=\; \prod_{i=1}^n e^{-2\pi i s_i r_i / p_i}, \qquad r_i = x \bmod p_i.$$

*Proof:* the CRT reconstruction says $x \equiv \sum_i r_i e_i \pmod N$, where $e_i = (N/p_i)\,y_i$ is $1 \bmod p_i$ and $0 \bmod p_j$ for $j \neq i$. So $sx \equiv \sum_i s e_i r_i \pmod N$, and

$$e^{-2\pi i s x/N} = \prod_i e^{-2\pi i s e_i r_i / N} = \prod_i e^{-2\pi i s y_i r_i / p_i},$$

the last step being the exact rational identity $e_i/N = y_i/p_i$. $\blacksquare$ (This is the Good–Thomas trick: the length-$N$ DFT is $n$ independent small DFTs, one per leg.) Note that $s \mapsto (s_1, \ldots, s_n)$ is itself a bijection $\mathbb{Z}_N \to \prod_i \mathbb{Z}_{p_i}$ — the frequency side has CRT coordinates too.

**Storage**, so the word "compact" means something. The dense array has $N$ entries. A rank-1 object has $\sum_i p_i$ entries. With $n = 9$ primes near 100, $N \approx 10^{18}$: the dense array has a quintillion entries; the rank-1 object has nine hundred. That ratio is the entire subject of this paper.

### The family

The compact object is a CRT-factorized representation of $f$. The family has two members:

- **primebit** — the rank-1 leaf of the family: a CP rank-1 tensor in the sense just defined, $f(x) = \prod_i v_i(x \bmod p_i)$, with one coordinate vector $v_i$ of length $p_i$ per modulus. Fully separable in residues.
- **tree network** — the general case: the same tensor carried as a network over the CRT coordinates — small factors on a few residue legs each, glued along bonds of dimension $\chi$, with treewidth $w$ — both bounded. Storage is $\sum_{\text{factors}} (\text{product of that factor's leg dimensions}) \le O(n)\cdot \chi^{w+1}\cdot \max_i p_i$, i.e. $\operatorname{polylog}(N)$ whenever the parameters are.

primebit is the $w = 0$ leaf of the same family; the CP decompositions of the Background sit at $w = 1$ with $\chi = R$. (A bare CP sum of rank $R > 1$ is the awkward middle case — see the note in The Scope of the Claim.)

### The four primitives

Four primitives come with the representation. Each acts **in place** on the compact object: the output is again a member of the same family, with the same bond dimensions and the same treewidth, and none of them ever materializes the $N$-element array.

- **`roll(d)`** — the shift $S^d f(x) = f(x+d)$. Addition is coordinatewise, so rolling is rolling: for a primebit, each vector is rolled, $v_i \leftarrow v_i(\,\cdot + d \bmod p_i)$, at $O(\sum p_i)$; for a network, each factor's $r_i$-axis is twisted by the same fixed permutation, at cost $O(\text{stored entries})$, with $\chi$ and $w$ untouched.
- **`dft`** — the DFT, in place, as per-leg small DFTs (Good–Thomas, by the character lemma). Each leg's data is replaced by its length-$p_i$ DFT: $O(\sum_i p_i^2)$ for a primebit — naive is fine, the $p_i$ are small — and for a network each factor's legs are transformed likewise. Bonds untouched, treewidth unchanged.
- **`dft_coeff(s)`** — a single frequency as one contraction: the probe. For a primebit the character lemma turns the defining sum into a product of per-leg inner products,
$$\hat f(s) = \prod_i \langle v_i, \mathrm{char}_i(s)\rangle, \qquad \mathrm{char}_i(s)[r] = e^{-2\pi i s_i r/p_i},$$
at $O(\sum p_i)$; for a network, contract the $n$ character factors in as one-leg guests, $O(n\,\chi^{w+1})$. This probe lemma is the whole engine: it makes $\hat f$ evaluable pointwise without ever forming it.
- **`born_sample`** — a draw from the Born distribution of the spectrum: $s$ with probability $|\hat f(s)|^2 / \|\hat f\|^2$. For a primebit this is direct, because the distribution factorizes per leg: $|\hat f(s)|^2 = \prod_i |\hat v_i(s_i)|^2$ — sample each $s_i$ independently from $|\hat v_i|^2$ and map back through CRT. For a tree network, sample the legs one at a time, clamping each answer into the network and contracting to get the next conditional — a sweep of contractions with the same $\chi^{w+1}$ shape. (A bare CP sum, Born-sampled naively as a sum of rank-one terms, mixes cross-terms $\lambda_r \overline{\lambda_s}$ and would need rejection or squaring-up; the network primitives exist precisely to route around that.)

---

# The Scope of the Claim

**The claim.** Conditional on the supplied representation — $f$ given as the compact object above, primebit or tree network, with $R = \operatorname{polylog}$ and $\chi, w$ bounded — the minimal period $T$ of a periodic $f$ is computable with high probability in $\mathrm{poly}(\log N, \chi, w, R)$ time — which is $\mathrm{polylog}(T)$ in the regime where $T$ is comparable to $N$ — while touching the $N$-element array zero times. The method is Shor's measurement step run on the compact classical state: Born-sampling the spectrum and applying Shor's own post-processing. It is BPP proper and promise-free, needing no assumption beyond periodicity. **Verification** is promise-free as well. (The cost claim is stated for tree networks, whose `born_sample` carries the bookkeeping through the bonds; Born-sampling a bare CP sum naively carries cross-terms and would need rejection or squaring-up; the rank-1 case is direct, because its Born distribution factorizes per leg.)

**What is assumed.** Only that the compact object is *supplied*. Nothing in the claim produces it. Where the object came from, whether it can be had for the functions we care about — that is the conjecture below, and it is separate.

**What is delivered.** $T$, the minimal period: found by sampling, checked by verification, with a retry loop. No promise like $T \mid N$ is required — when the teeth smear, continued fractions take over — and no quantum anything is involved.

**What is conjectured — and separate from all of the above.** Whether modular exponentiation, $f(x) = a^x \bmod N$, admits such a representation over a coordinate system we can *name* without already knowing $T$ — bits, or the CRT coordinates of the known $N$. Over $\mathbb{Z}/T$ itself a rank-1 representation does exist, but producing it requires knowing $T$: you cannot even say how long the coordinate vector is. The circularity there is total. The conjecture concerns a nameable coordinate system, and it is a conjecture, not a theorem.

---

# Algorithm

Everything below consumes the compact representation as its input and touches the $N$-element array zero times. Why the representation is demanded with both $R = \operatorname{polylog}$ and bounded $w$ was settled under Definition: Treewidth — CP rank alone does not capture all efficient contraction structures, and contraction costs $O(n\cdot\chi^{w+1})$. Three facts do the work; a fourth checks it. All are already visible in the primebit code.

**The pipeline in one breath:** (1) hold `f` as a compact CRT-factorized object (primebit = rank-1 leaf of the family; tree network = general case); (2) the shift operator and the DFT both act *in place* on this family (per-coordinate rolls, per-leg small DFTs — Good–Thomas, the `dft` primitive); (3) the DFT diagonalizes shifts, which yields a promise-free identity: minimal period T = N / gcd(N, supp f̂); (4) the support of f̂ is literally the hidden subgroup Δ·Z/N with Δ = N/T — the quantum algorithm *samples* it (measurement), the white-box representation lets you *query* it (one contraction per frequency); (5) recover Δ, verify.

**Fact 1 — two operators act in place.** Both proofs were given when the primitives were defined; what matters here is what they buy. The shift maps the family to itself, so equality-testing $f$ against $S^d f$ is one contraction: by Cauchy–Schwarz, $f = S^d f$ exactly when $\langle f, S^d f\rangle = \|f\|^2$, and the Background table prices both sides at $O(nR^2)$ — or $O(n\,\chi^{w+1})$. (The code compares the rolled vectors directly, which is the rank-1 shortcut for the same test.) Likewise `dft` maps the family to itself, and the probe lemma (`dft_coeff`) makes any single frequency $\hat f(s)$ evaluable at the cost of one contraction. This probe lemma is the whole engine: everything below queries the spectrum pointwise, one frequency at a time, and never forms the $N$-length array.

**Fact 2 — the spectral identity.** The DFT diagonalizes shifts. One change of variables ($y = x + d$):

$$\widehat{S^d f}\,(s) = \sum_x f(x+d)\,\omega^{sx} = \sum_y f(y)\,\omega^{s(y-d)} = \omega^{-sd}\,\hat f(s), \qquad \omega = e^{-2\pi i/N}.$$

So $S^d f = f$ if and only if $\omega^{sd} = 1$ for every $s$ with $\hat f(s) \neq 0$ — that is, $N \mid ds$ for all $s$ in the support. And $N$ divides every $d\cdot s$ in a set exactly when it divides $d$ times the gcd of the set together with $N$. Hence, with no promise beyond periodicity (here $\gcd(N, \operatorname{supp}\hat f)$ means the gcd of $N$ with every $s$ at which $\hat f(s) \neq 0$):

$$S^d f = f \iff \gcd\big(N, \operatorname{supp}\hat f\big) \;\big|\; d, \qquad\text{so the minimal period is}\qquad T \;=\; \frac{N}{\gcd\big(N, \operatorname{supp}\hat f\big)}.$$

When $T \mid N$ this says $\hat f$ is a comb: nonzero exactly on the subgroup $\Delta\mathbb{Z}_N$, $\Delta = N/T$, teeth of height $k\,\hat g(u)$, $k = N/T$, where $\hat g$ is the length-$T$ DFT of the single-period profile. (Derivation: write $x = a + jT$ and sum the geometric series over $j$; it collapses to $N/T$ when $\Delta \mid s$ and to $0$ otherwise.) **The peak spacing is the answer.** (Dually, the *support* of $\hat f$ is periodic with co-period $\Delta = N/T$: the transform swaps a period for a co-period.) The hidden abelian subgroup $\Delta\mathbb{Z}_N \subseteq \mathbb{Z}_N$ has been made literal — support, not structure. The quantum algorithm samples this support via measurement; the compact representation queries it, because the probe lemma makes $\hat f$ evaluable pointwise.

**Fact 3 — finding the peaks (sampling: BPP, promise-free).** This is Shor's measurement step run on a classical compact state, and the attached code already contains it: `born_sample(dft(f))` draws $s$ from the Born distribution of the spectrum, which places all its mass on the teeth. Each hit is $s = \Delta u$; Shor's own post-processing applies verbatim: with $m = O(\log N)$ samples, $T = N/\gcd(N, s_1, \ldots, s_m)$ w.h.p. — the samples are random multiples of $\Delta$, and random multiples share a spurious common factor with a probability that $O(\log N)$ draws drive to zero. When $T \nmid N$ — when the domain is not a multiple of the period — the teeth smear into Dirichlet kernels and the gcd is replaced by continued fractions on $s/N$, which read the spacing off the smeared peaks. Verify each candidate (below) and retry on failure. This is honest BPP.

**Fact 4 — verification.** Given a candidate $T$: (i) $S^T f = f$ — one in-place roll, one contraction (Fact 1); (ii) minimality — for each prime $q \mid T$, check $S^{T/q} f \neq f$. Why the prime divisors suffice: the periods of $f$ are exactly the multiples of the minimal one; so if $T$ were not minimal, some $T/q$ (with $q$ a prime factor of $T/T_{\min}$) would also be a period, and the check would catch it. Factoring $T$ is cheap here: in the comb case $T \mid N$ and $N$ is ours — smooth by construction. Verification is promise-free; only peak location carries assumptions, and the retry loop discharges them.

**Cost.**

| step | cost |
|---|---|
| hold the object | $\sum p_i$ (primebit) or $O(n)\cdot\chi^{w+1}\cdot\max_i p_i$ (network) — $\operatorname{polylog}(N)$ |
| one probe (`dft_coeff`) | $O(n\,\chi^{w+1})$; $O(\sum p_i)$ in the rank-1 case |
| one Born draw | one contraction sweep, same shape |
| $O(\log N)$ draws + gcd | $O(\log N)$ sweeps |
| verification | $O(\log N)$ probes + arithmetic |

Total: $O(\log N)$ samples at one Born-sampling sweep each, plus poly verification: $\mathrm{poly}(\log N, \chi^w, R) = \mathrm{polylog}(T)$ — $\log T \le \log N$, and the two are comparable in the regime that matters. Compare the black-box lower bound of $\Theta(\sqrt{T})$ queries even with birthday sampling. The entire exponential gap is purchased by the compact representation — which is the next section's exactly.

```python
def roll(pb: Primebit, d: int) -> Primebit:
    """(S^d f)(x) = f(x + d): coordinatewise, since (x+d) mod p_i = (x mod p_i + d) mod p_i."""
    return [np.roll(v, -(d % len(v))) for v in pb]   # np.roll(v, -d)[r] == v[(r + d) % p]

def is_period(pb: Primebit, d: int) -> bool:         # rank-1 case: roll each coordinate
    return all(np.array_equal(v, np.roll(v, -(d % len(v)))) for v in pb)

def period_by_sampling(pb: Primebit, rng, shots: int = 64) -> int:
    s = born_sample(dft(pb), rng, shots)             # Born mass sits on the teeth
    T = length(pb) // reduce(gcd, s, length(pb))     # Shor's post-processing, verbatim
    # ...verify, check minimality, resample on failure...
    assert is_period(pb, T) and not any(is_period(pb, T // q) for q, _ in factorize(T))
    return T
```

# Condition

I said that the $BPP$–$BQP$ separation is a sort of sleight of hand upon the reader because it requires that things which are white-box in reality are black-box. This presented method is itself kind of a sleight of hand upon us, but only one of thinking, not of physics.

Computing a minimal tensor rank decomposition is itself a vicious problem. It is NP-hard in general, and the rank function is not even continuous. It exhibits border-rank phenomena where

$$\operatorname{rank}_\otimes(F) > \liminf_{\epsilon \to 0} \operatorname{rank}_\otimes(F + \epsilon G)$$

So finding the period of a specific $f$ depends extremely hard on what representation we can get for it, not merely on what representation exists in principle. This is why our main result is stated conditionally, and why the conjecture that modular exponentiation

$$f(x) = a^x \bmod N$$

admits a low-rank, low-treewidth tensor representation is stated as a conjecture rather than a theorem. Our algorithm would then immediately yield a classical $\mathrm{polylog}(T)$ factoring-era period finder for it.
