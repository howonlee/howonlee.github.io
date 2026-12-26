Butlerian Note: All the LaTeX and the visualizations were done by LLM. All the writing was done by me.

# Introduction

There is a naivety that people often get caught up in when they see the edifice of quantum computing: "What if we could just do quantum computing for a subset of the overall problem when dealing with problems and just do classical computing for the rest?"

In fact, that is already baked into the notion of quantum computing in the first place. 4000 classical bits of memory is so cheap that it's impossible to actually buy as few as 4000 bits: you are forced to buy 2 GB and then to do the division to find how enormously cheap 4000 bits. Boggles the mind.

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

A _tensor contraction_ is a generalization over the dot product, matrix multiplication, and a lot of other such prospective operations over tensors (recall a vector is a tensor, and so is a matrix, etc). The generalization consists of the operation of summing over one or more shared indices of two tensors. In the language of tensor networks, this corresponds to connecting their legs.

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

### Why we care about that

If we have the tensor contractions done right, we can compute quantities very efficiently.

| Operation | Expression | Cost |
|---|---|---|
| Evaluate a function | $f(x)$ | $O(nR)$ |
| Sum over all inputs | $\sum_x f(x)$ | $O(nR)$ |
| Compute an inner product | $\sum_x \overline{f(x)}g(x)$ | $O(nR^2)$ |
| Compute a squared norm | $\sum_x \lvert f(x)\rvert^2$ | $O(nR^2)$ |

These costs assume that the low-rank decompositions are already available.

# Definition: Treewidth

The treewidth is the size of the largest "frontier" that cannot be avoided when decomposing a graph into a tree, minus one.

$$\operatorname{tw}(G) = \min_{\text{tree decompositions } \mathcal{T}} \max_{\text{bags } B \in \mathcal{T}} \big(|B| - 1\big),$$

where a tree decomposition covers all vertices and edges of $G$ with bags arranged in a tree such that every vertex's bags form a connected subtree.

# The Representation

The pipeline below uses a vocabulary the two definitions above do not cover, so it is fixed here before the algorithm. The compact object is a CRT-factorized representation of $f$ over the known modulus $N = p_1 p_2 \cdots p_n$: the coordinates of a point $x$ are its residues $(x \bmod p_1, \ldots, x \bmod p_n)$, which the Chinese remainder theorem identifies with $x$. The moduli are ours — chosen, known, and small. The family of compact objects has two members:

- **primebit** — the rank-1 leaf of the family: a CP rank-1 tensor in the sense just defined, $f(x) = \prod_i v_i(x \bmod p_i)$, with one coordinate vector $v_i$ of length $p_i$ per modulus.
- **tree network** — the general case: the same tensor carried as a network over the CRT coordinates, with bounded bond dimension $\chi$ and bounded treewidth.

Four primitives come with the representation; each acts in place on the compact object:

- **`roll`** — the shift $S^d f(x) = f(x+d)$.
- **`dft`** — the DFT applied in place, as per-leg small DFTs (Good–Thomas).
- **`dft_coeff`** — a single frequency as one contraction: the probe.
- **`born_sample`** — a draw from the Born distribution of the spectrum.

# The Scope of the Claim

**The claim in one paragraph:** Conditional on the supplied representation — $f$ given as the compact object above, primebit or tree network, with $R = \operatorname{polylog}$ and bounded $w$ — the minimal period $T$ is computable in $\mathrm{polylog}(T)$ time while touching the $N$-element array zero times. The method is Shor's measurement step run on the compact classical state — Born-sampling the spectrum and applying Shor's own post-processing — and it is BPP proper and promise-free, needing no assumption beyond periodicity. (The cost claim is for tree networks, since Born-sampling a CP sum carries cross-terms and would need rejection or squaring-up; the rank-1 case is direct.) **Verification** is promise-free as well. **Conjectural**, and separate from all of the above: whether modular exponentiation admits such a representation over a coordinate system we can name without already knowing $T$ — bits, or the CRT coordinates of the known $N$. Over $\mathbb{Z}/T$ itself a rank-1 representation does exist, but producing it is equivalent to knowing $T$'s factorization, so the circularity there is total; the conjecture concerns a nameable coordinate system, and it is a conjecture, not a theorem.

# Algorithm

Our algorithm finds the period of $f$ in $\text{BPP}$ in $\mathrm{polylog}(T)$ time if there is such a low-rank, low-treewidth representation. The treewidth condition matters because CP rank alone does not capture all efficient contraction structures. A tensor network with treewidth $w$ and bounded bond dimension $\chi$ contracts in $O(n \cdot \chi^{w+1})$, which is why we pair the two parameters:

$$\text{cost of contracting } F \;\asymp\; n \cdot \chi^{\,w+1},$$

and demand both $R = \operatorname{polylog}$ and bounded $w$.

**The pipeline in one breath:** (1) hold `f` as a compact CRT-factorized object (primebit = rank-1 leaf of the family; tree network = general case); (2) the shift operator and the DFT both act *in place* on this family (per-coordinate rolls, per-leg small DFTs — Good–Thomas, the `dft` primitive); (3) the DFT diagonalizes shifts, which yields a promise-free identity: minimal period T = N / gcd(N, supp f̂); (4) the support of f̂ is literally the hidden subgroup Δ·Z/N with Δ = N/T — the quantum algorithm *samples* it (measurement), the white-box representation lets you *query* it (one contraction per frequency); (5) recover Δ, verify.

Everything below consumes the compact representation as an oracle-input and touches the N-element array zero times. Three facts, all already visible in the primebit code.

**1. Two operators act in place.** On CRT coordinates, addition is coordinatewise: $(x+d) \bmod p_i = ((x \bmod p_i) + d) \bmod p_i$. So the shift $S^d f(x) = f(x+d)$ maps the family to itself — each coordinate vector is rolled, $O(\sum p_i)$ for a primebit; each physical leg of a network is twisted by a permutation, bond dimensions untouched. Equality-testing $f$ against $S^d f$ is likewise one contraction. Likewise the DFT: by CRT, $e^{-2\pi i s x / N} = \prod_i e^{-2\pi i s_i r_i / p_i}$ with $s_i = s\,y_i \bmod p_i$, $y_i = (N/p_i)^{-1} \bmod p_i$, so $\hat f$ is obtained by DFT'ing each leg in place — treewidth and bond dimension unchanged (`dft`), and a **single frequency is one probe**: one contraction, $O(n\chi^{w+1})$, or $O(\sum p_i)$ in the rank-1 case (`dft_coeff`). This probe lemma is the whole engine.

**2. The spectral identity.** The DFT diagonalizes shifts: $S^d \hat f(s) = e^{-2\pi i d s/N}\hat f(s)$. Hence, with no promise beyond periodicity:

$$S^d f = f \iff \forall s \in \operatorname{supp}\hat f:\; N \mid ds \iff \gcd(N, \operatorname{supp}\hat f) \;\big|\; d,$$

so the minimal period is

$$T \;=\; \frac{N}{\gcd\big(N, \operatorname{supp}\hat f\big)}.$$

When $T \mid N$ this says $\hat f$ is a comb: nonzero exactly on the subgroup $\Delta\mathbb{Z}_N$, $\Delta = N/T$, teeth of height $k\,\hat g(u)$, $k = N/T$, where $\hat g$ is the length-$T$ DFT of the single-period profile. **The peak spacing is the answer.** (Dually, $\hat f$ is itself periodic with period $N/T$: the transform swaps a period for a co-period.) The hidden abelian subgroup $\Delta\mathbb{Z}_N \subseteq \mathbb{Z}_N$ has been made literal — support, not structure. The quantum algorithm samples this support via measurement; the compact representation queries it, because the probe lemma makes $\hat f$ evaluable pointwise.

**3. Finding the peaks — sample it (BPP, promise-free).** This is Shor's measurement step run on a classical compact state, and the attached code already contains it: `born_sample(dft(f))` draws $s$ from the Born distribution of the spectrum, which places all its mass on the teeth. Each hit is $s = \Delta u$; Shor's own post-processing applies verbatim: with $m = O(\log N)$ samples, $T = N/\gcd(N, s_1, \ldots, s_m)$ w.h.p.; when $T \nmid N$ the teeth smear into Dirichlet kernels and the gcd is replaced by continued fractions on $s/N$. Verify each candidate (below) and retry on failure. This is honest BPP.

**4. Verification.** Given candidate $T$: (i) $S^T f = f$ — one in-place roll, one comparison; (ii) minimality — for each prime $q \mid T$, check $S^{T/q} f \neq f$. Verification is promise-free; only peak location carries assumptions, and the retry loop discharges them.

**Cost.** $O(\log N)$ samples at one Born-sampling contraction each, plus poly verification: $\mathrm{poly}(\log N, \chi^w, R) = \mathrm{polylog}(T)$. Compare the black-box lower bound of $\Theta(\sqrt{T})$ queries even with birthday sampling. The entire exponential gap is purchased by the compact representation — which is the next section's exactly.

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
