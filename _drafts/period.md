Introduction
---

There is a naivety that people often get caught up in when they see the edifice of quantum computing: "What if we could just do quantum computing for a subset of the overall problem when dealing with problems and just do classical computing for the rest?"

In fact, that is already baked into the notion of quantum computing in the first place. 4000 classical bits of memory is so cheap that it's impossible to actually buy as few as 4000 bits: you are forced to buy 2 GB and then the division to find how enormously cheap 4000 bits boggles the mind. 4000 quality, entangling, error-corrected, non-adiabatic quantum bits is beyond the current capability of the human race. Perhaps if a world-power nation-state decided to devote 5% of its GDP to it for a decade, maybe.

The Sleight of Hand
---

So what is the core, ineluctable thing that needs to be done by a quantum system for the most serious quantum problems (that of finding hidden abelian subgroups, chief among them the hidden abelian subgroup of integer factorizations of large semiprime integers)? Period finding. Given a $f(x)$, find $T$ such that $f(x) = f(x + T)$. Trivial when you are allowed to take $O(T)$ computation, but Shor's algorithm doesn't. It takes $polylog(T)$, much, much faster. This, and only this, is the quantum magic, the light on the face of the deep.

There is a sort of sleight of hand when folks prove the separation between $BPP$ and $BQP$ where the definition of the computation needed to make the separation depends upon the computation itself being a black box. But the grand _thing_ we care about computing the period of in $BQP$ with Shor's algorithm is modular exponentiation, which is very white-box. Ordinary folks implement modular exponentiation all the time. Montgomery's algorithm shows that even the fine details of the implementation matter in practical cases, even.

We present a general $polylog(T)$ algorithm in $BPP$ for period finding for white-box functions with low tensor rank and treedwidth by a definition we will give. We conjecture but do not prove that modular exponentiation can be represented in low tensor rank and treewidth.

Definition: Tensor Rank
---

What we mean by tensor rank is the following. Any multivariate function $f: \{0,1\}^n \to \mathbb{C}$ can be reshaped into a tensor $F \in \mathbb{C}^{2 \times 2 \times \cdots \times 2}$ with $n$ legs, where each leg corresponds to one bit of the input:

$$F_{x_1 x_2 \cdots x_n} = f(x_1, x_2, \ldots, x_n).$$

A tensor rank decomposition (in the sense of the CANDECOMP/PARAFAC decomposition) writes this tensor as a sum of rank-one tensors:

$$F_{x_1 \cdots x_n} = \sum_{r=1}^{R} \lambda_r \prod_{i=1}^{n} U^{(i)}_{r,\, x_i},$$

where each $U^{(i)} \in \mathbb{C}^{2 \times R}$ is a factor matrix acting on leg $i$, and the $\lambda_r$ are scalar weights. The **tensor rank** of $f$ is the minimal such $R$:

$$\operatorname{rank}_\otimes(f) = \min \left\{ R \;:\; F = \sum_{r=1}^{R} \lambda_r\, U^{(1)}_r \otimes U^{(2)}_r \otimes \cdots \otimes U^{(n)}_r \right\}.$$

The main thing is the scaling with $n$. An arbitrary tensor needs $2^n$ numbers to specify. But a tensor of rank $R$ admits a compact representation with only $O(nR)$ parameters — each factor matrix contributes $2R$ entries per leg. If $R$ grows only polynomially (or even polylogarithmically) in $n$, the whole function fits in classical memory and can be contracted efficiently. In particular, contractions of such a decomposition cost $O(n R^2)$, so a low-rank representation turns an exponentially large object into a computationally tame one.

Definition: Treewidth, Contraction Cost
---

The treewidth is the size of the largest "frontier" you can't avoid when decomposing a graph into a tree, minus one.

$$\operatorname{tw}(G) = \min_{\text{tree decompositions } \mathcal{T}} \max_{\text{bags } B \in \mathcal{T}} \big(|B| - 1\big),$$

where a tree decomposition covers all vertices and edges of $G$ with bags arranged in a tree such that every vertex's bags form a connected subtree.

Algorithm
---

Our algorithm finds the period of $f$ in $\text{BPP}$ in $\mathrm{polylog}(T)$ time if there is such a low-rank, low-treewidth representation. The treewidth condition matters because CP rank alone does not capture all efficient contraction structures. a tensor network with treewidth $w$ and bounded bond dimension $\chi$ contracts in $O(n \cdot \chi^{w+1})$, which is why we pair the two parameters:

$$\text{cost of contracting } F \;\asymp\; n \cdot \chi^{\,w+1},$$

and demand both $R = \operatorname{polylog}$ and bounded $w$.

Condition
---

I said that the $BPP$ - $BQP$ separation is a sort of sleight of hand upon the reader because it requires that things which are white-box in reality are black-box. This presented method is itself kind of a sleight of hand upon us, but only one of thinking, not of physics.

Computing a minimal tensor rank decomposition is itself a vicious problem. It is NP-hard in general, and the rank function is not even continuous. It exhibits border-rank phenomena where $\operatorname{rank}_\otimes(F) > \liminf_{\epsilon \to 0} \operatorname{rank}_\otimes(F + \epsilon G)$. So finding the period of a specific $f$ depends extremely hard on what representation we can get for it, not merely on what representation exists in principle. This is why our main result is stated conditionally, and why the conjecture that modular exponentiation

$$f(x) = a^x \bmod N$$

admits a low-rank, low-treewidth tensor representation is stated as a conjecture rather than a theorem. Our algorithm would then immediately yield a classical $\mathrm{polylog}(T)$ factoring-era period finder for it.
