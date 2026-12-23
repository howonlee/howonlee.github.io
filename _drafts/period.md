# Introduction

There is a naivety that people often get caught up in when they see the edifice of quantum computing: "What if we could just do quantum computing for a subset of the overall problem when dealing with problems and just do classical computing for the rest?"

In fact, that is already baked into the notion of quantum computing in the first place. 4000 classical bits of memory is so cheap that it's impossible to actually buy as few as 4000 bits: you are forced to buy 2 GB and then the division to find how enormously cheap 4000 bits boggles the mind. 4000 quality, entangling, error-corrected, non-adiabatic quantum bits is beyond the current capability of the human race. Perhaps if a world-power nation-state decided to devote 5% of its GDP to it for a decade, maybe.

# The Sleight of Hand

So what is the core, ineluctable thing that needs to be done by a quantum system for the most serious quantum problems (that of finding hidden abelian subgroups, chief among them the hidden abelian subgroup of integer factorizations of large semiprime integers)? Period finding. Given a $f(x)$, find $T$ such that $f(x) = f(x + T)$. Trivial when you are allowed to take $O(T)$ computation, but Shor's algorithm doesn't. It takes $polylog(T)$, much, much faster. This, and only this, is the quantum magic, the light on the face of the deep.

There is a sort of sleight of hand when folks prove the separation between $BPP$ and $BQP$ where the definition of the computation needed to make the separation depends upon the computation itself being a black box. But the grand *thing* we care about computing the period of in $BQP$ with Shor's algorithm is modular exponentiation, which is very white-box. Ordinary folks implement modular exponentiation all the time. Montgomery's algorithm shows that even the fine details of the implementation matter in practical cases, even.

We present a general $polylog(T)$ algorithm in $BPP$ for period finding for white-box functions with low tensor rank and treewidth by a definition we will give. We conjecture but do not prove that modular exponentiation can be represented in low tensor rank and treewidth.

# Definition: Tensor Rank

What we mean by tensor rank is the following. Any multivariate function $f: \{0,1\}^n \to \mathbb{C}$ can be reshaped into a tensor $F \in \mathbb{C}^{2 \times 2 \times \cdots \times 2}$ with $n$ legs, where each leg corresponds to one bit of the input:

$$F_{x_1 x_2 \cdots x_n} = f(x_1, x_2, \ldots, x_n).$$

A tensor rank decomposition (in the sense of the CANDECOMP/PARAFAC decomposition) writes this tensor as a sum of rank-one tensors:

$$F_{x_1 \cdots x_n} = \sum_{r=1}^{R} \lambda_r \prod_{i=1}^{n} U^{(i)}_{r,\, x_i},$$

where each $U^{(i)} \in \mathbb{C}^{2 \times R}$ is a factor matrix acting on leg $i$, and the $\lambda_r$ are scalar weights. The **tensor rank** of $f$ is the minimal such $R$:

$$\operatorname{rank}_\otimes(f) = \min \left\{ R \;:\; F = \sum_{r=1}^{R} \lambda_r\, U^{(1)}_r \otimes U^{(2)}_r \otimes \cdots \otimes U^{(n)}_r \right\}.$$

The main thing is the scaling with $n$. An arbitrary tensor needs $2^n$ numbers to specify. But a tensor of rank $R$ admits a compact representation with only $O(nR)$ parameters — each factor matrix contributes $2R$ entries per leg. If $R$ grows only polynomially (or even polylogarithmically) in $n$, the whole function fits in classical memory and can be contracted efficiently. In particular, contractions of such a decomposition cost $O(n R^2)$, so a low-rank representation turns an exponentially large object into a computationally tame one.

# Definition: Treewidth, Contraction Cost

The treewidth is the size of the largest "frontier" you can't avoid when decomposing a graph into a tree, minus one.

$$\operatorname{tw}(G) = \min_{\text{tree decompositions } \mathcal{T}} \max_{\text{bags } B \in \mathcal{T}} \big(|B| - 1\big),$$

where a tree decomposition covers all vertices and edges of $G$ with bags arranged in a tree such that every vertex's bags form a connected subtree.

# Algorithm

Our algorithm finds the period of $f$ in $\text{BPP}$ in $\mathrm{polylog}(T)$ time if there is such a low-rank, low-treewidth representation. The treewidth condition matters because CP rank alone does not capture all efficient contraction structures. A tensor network with treewidth $w$ and bounded bond dimension $\chi$ contracts in $O(n \cdot \chi^{w+1})$, which is why we pair the two parameters:

$$\text{cost of contracting } F \;\asymp\; n \cdot \chi^{\,w+1},$$

and demand both $R = \operatorname{polylog}$ and bounded $w$.

**The pipeline in one breath:** (1) hold `f` as a compact CRT-factorized object (primebit = rank-1 leaf of the family; tree network = general case); (2) the shift operator and the DFT both act *in place* on this family (per-coordinate rolls, per-leg small DFTs — Good–Thomas, exactly your `dft`); (3) the DFT diagonalizes shifts, which yields a promise-free identity: minimal period T = N / gcd(N, supp f̂); (4) the support of f̂ is literally the hidden subgroup Δ·Z/N with Δ = N/T — the quantum algorithm *samples* it (measurement), your white-box representation lets you *query* it (one contraction per frequency); (5) recover Δ, verify.

About your bisection instinct: it's right, but it needs one repair. An exactly-periodic signal has a **comb** spectrum — exactly zero off the teeth — so there is no envelope and no unimodality to bisect on. You cannot bisect the frequency axis. What you *can* bisect is the **divisor lattice**: the predicate "is there a peak at N/q^j" turns out to equal "q^j divides T," which is monotone in j. That's the rigorous version of "bisection search to find the peak."

Everything below consumes the compact representation as an oracle-input and touches the N-element array zero times. Three facts, all already visible in the primebit code.

**1. Two operators act in place.** On CRT coordinates, addition is coordinatewise: $(x+d) \bmod p_i = ((x \bmod p_i) + d) \bmod p_i$. So the shift $S^d f(x) = f(x+d)$ maps the family to itself — each coordinate vector is rolled, $O(\sum p_i)$ for a primebit; each physical leg of a network is twisted by a permutation, bond dimensions untouched. Equality-testing $f$ against $S^d f$ is likewise one contraction. Likewise the DFT: by CRT, $e^{-2\pi i s x / N} = \prod_i e^{-2\pi i s_i r_i / p_i}$ with $s_i = s\,y_i \bmod p_i$, $y_i = (N/p_i)^{-1} \bmod p_i$, so $\hat f$ is obtained by DFT'ing each leg in place — treewidth and bond dimension unchanged (`dft`), and a **single frequency is one probe**: one contraction, $O(n\chi^{w+1})$, or $O(\sum p_i)$ in the rank-1 case (`dft_coeff`). This probe lemma is the whole engine.

**2. The spectral identity.** The DFT diagonalizes shifts: $S^d \hat f(s) = e^{-2\pi i d s/N}\hat f(s)$. Hence, with no promise beyond periodicity:

$$S^d f = f \iff \forall s \in \operatorname{supp}\hat f:\; N \mid ds \iff \gcd(N, \operatorname{supp}\hat f) \;\big|\; d,$$

so the minimal period is

$$T \;=\; \frac{N}{\gcd\big(N, \operatorname{supp}\hat f\big)}.$$

When $T \mid N$ this says $\hat f$ is a comb: nonzero exactly on the subgroup $\Delta\mathbb{Z}_N$, $\Delta = N/T$, teeth of height $k\,\hat g(u)$, $k = N/T$, where $\hat g$ is the length-$T$ DFT of the single-period profile. **The peak spacing is the answer.** (Dually, $\hat f$ is itself periodic with period $N/T$: the transform swaps a period for a co-period.) The hidden abelian subgroup $\Delta\mathbb{Z}_N \subseteq \mathbb{Z}_N$ has been made literal — support, not structure. The quantum algorithm samples this support via measurement; the compact representation queries it, because the probe lemma makes $\hat f$ evaluable pointwise. Membership queries are strictly stronger than coset samples, and the difference is exactly determinism.

**3. Finding the peaks — Route A, sample it (BPP, promise-free).** This is Shor's measurement step run on a classical compact state, and the attached code already contains it: `born_sample(dft(f))` draws $s$ from the Born distribution of the spectrum, which places all its mass on the teeth. Each hit is $s = \Delta u$; Shor's own post-processing applies verbatim: with $m = O(\log N)$ samples, $T = N/\gcd(N, s_1, \ldots, s_m)$ w.h.p.; when $T \nmid N$ the teeth smear into Dirichlet kernels and the gcd is replaced by continued fractions on $s/N$. Verify each candidate (below) and retry on failure. This is honest BPP.

**4. Finding the peaks — Route B, bisect for it (deterministic, under a flatness promise).** The naive instinct — bisect on $|\hat f(s)|$ for the first peak — fails, and it is worth saying why: a comb has exact zeros between teeth; there is no envelope, nothing monotone, unless one windows (and the window function $1[x<N]$ is treewidth-$O(1)$ on bit-level legs but is not a product in CRT coordinates). The correct bisection is on the divisor lattice, not the frequency axis. Factor the moduli — they are ours, and small. For each prime power $q^e \,\|\, N$ and $j \in [0, e]$:

$$C_j \;:=\; \big[\hat f(N/q^j) \text{ is a peak}\big] \;=\; \big[\Delta \mid N/q^j\big] \;=\; \big[q^j \mid T\big],$$

monotone in $j$. Bisect: $O(\log N)$ probes total, each one contraction, yielding $T = \prod_q q^{j^\*}$ — with its factorization handed over for free, which is precisely what the minimality check needs. The forward direction ($\Delta \mid s \Rightarrow \hat f(s) \neq 0$) is where an assumption lives: the tooth at $N/q^j$ has height $k\,\hat g(T/q^j)$ and must not be a vanishing $\hat g$-coefficient. State it as: every tooth carries at least a $1/\mathrm{poly}(N)$ fraction of the spectral $L^2$ mass — the same flatness Shor's analysis demands of the final measurement distribution. Route A needs no such promise; Route B needs no randomness. They are the two classical extremes of querying a hidden subgroup.

**5. Verification.** Given candidate $T$: (i) $S^T f = f$ — one in-place roll, one comparison; (ii) minimality — for each prime $q \mid T$, check $S^{T/q} f \neq f$. Verification is promise-free; only peak location carries assumptions, and Route A's retry loop discharges them.

**Cost.** $O(\log N)$ probes at $O(n\chi^{w+1})$ each, plus poly verification: $\mathrm{poly}(\log N, \chi^w, R) = \mathrm{polylog}(T)$. Compare the black-box lower bound of $\Theta(\sqrt{T})$ queries even with birthday sampling. The entire exponential gap is purchased by the compact representation — which is the next section's exactly.

```python
def roll(pb: Primebit, d: int) -> Primebit:
    """(S^d f)(x) = f(x + d): coordinatewise, since (x+d) mod p_i = (x mod p_i + d) mod p_i."""
    return [np.roll(v, -(d % len(v))) for v in pb]   # np.roll(v, -d)[r] == v[(r + d) % p]

def is_period(pb: Primebit, d: int) -> bool:         # rank-1 case: roll each coordinate
    return all(np.array_equal(v, np.roll(v, -(d % len(v)))) for v in pb)

def period_by_bisection(pb: Primebit, theta: float) -> int:      # Route B
    T = 1
    for p in moduli(pb):
        for q, e in factorize(p).items():            # moduli are ours and small
            lo, hi = 0, e                            # largest j with q^j | T; C_j monotone
            while lo < hi:
                mid = (lo + hi + 1) // 2
                if abs(dft_coeff(pb, length(pb) // q**mid))**2 >= theta: lo = mid
                else: hi = mid - 1
            T *= q**lo
    assert is_period(pb, T) and not any(is_period(pb, T // q) for q, _ in factorize(T))
    return T

def period_by_sampling(pb: Primebit, rng, shots: int = 64) -> int:   # Route A
    s = born_sample(dft(pb), rng, shots)             # Born mass sits on the teeth
    T = length(pb) // reduce(gcd, s, length(pb))     # Shor's post-processing, verbatim
    # ...verify, check minimality, resample on failure...
```

---

## A sharpening worth adding to the Condition section

Your conjecture can be tightened, and the tightening strengthens your circularity point. $f(x) = a^x \bmod N$ is **already rank 1** — over $\mathbb{Z}/T$ itself. Writing $T = \prod_i q_i^{e_i}$ and the CRT reconstruction $x = \sum_i r_i M_i y_i \bmod T$, exponents add: $a^x = \prod_i (a^{M_i y_i})^{r_i}$. Each coordinate vector is geometric with ratio $w_i = a^{M_i y_i}$, and $w_i^{q_i^{e_i}} = (a^T)^{y_i} = 1$ — so the ratios are precisely roots of unity, which is exactly the case where your docstring says a geometric sequence *does* factor over CRT coordinates. So: a perfect primebit, rank 1, over the very group whose structure is the answer. The conjecture is therefore not "does a low-rank representation exist" (it does, rank 1, over $\mathbb{Z}/T$ — and producing it is equivalent to knowing $T$'s factorization, so the circularity is total, not incidental) but "**does one exist over a coordinate system we can name without already knowing $T$**" — bits, or the CRT coordinates of the known $N$. That's the honest statement, and it's a better one.

---

## Loose ends the section should acknowledge

- **Flatness promise**: needed only for Route B; fold it into the theorem statement or lean on Route A.
- **CP-rank sums vs. tree networks**: probes, shifts, and the DFT-in-place are fine for both; but Born *sampling* a sum has cross-terms — for CP sums Route A needs rejection or squaring-up, while tree networks sample cleanly by sequential marginal contractions. Say "tree networks" where you claim Route A's cost.
- **$T \nmid N$**: Route B's clean identity assumes $f$ lives on $\mathbb{Z}/N$ (period dividing the modulus); the windowed case reverts to continued fractions. One sentence suffices.
- **The file is missing one primitive**: `roll`. It's a one-liner (above), and the essay's algorithm section references it, so add it.
- **Labeling**: Route B is deterministic (ZPP-with-promise flavored); only Route A is BPP proper. Your abstract currently claims BPP — have the section support that claim via Route A explicitly.

The conceptual throughline I'd keep visible: quantum gives you coset *samples* of the hidden subgroup; the white-box compact representation gives you membership *queries*; the FFT-in-place is what converts one into the other, and bisection is what membership queries buy you that sampling can't.

# Condition

I said that the $BPP$–$BQP$ separation is a sort of sleight of hand upon the reader because it requires that things which are white-box in reality are black-box. This presented method is itself kind of a sleight of hand upon us, but only one of thinking, not of physics.

Computing a minimal tensor rank decomposition is itself a vicious problem. It is NP-hard in general, and the rank function is not even continuous. It exhibits border-rank phenomena where $\operatorname{rank}_\otimes(F) > \liminf_{\epsilon \to 0} \operatorname{rank}_\otimes(F + \epsilon G)$. So finding the period of a specific $f$ depends extremely hard on what representation we can get for it, not merely on what representation exists in principle. This is why our main result is stated conditionally, and why the conjecture that modular exponentiation

$$f(x) = a^x \bmod N$$

admits a low-rank, low-treewidth tensor representation is stated as a conjecture rather than a theorem. Our algorithm would then immediately yield a classical $\mathrm{polylog}(T)$ factoring-era period finder for it.
