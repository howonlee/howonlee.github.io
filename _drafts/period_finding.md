Fast Classical Period Finding of Stuff You Can Represent in Low-Rank Tensors
---

1. For $a$ coprime to $n$, the period of $a^x\bmod n$ is the multiplicative order $r$, the smallest positive integer with $a^r\equiv 1\pmod n$.
2. Writing $x$ in binary factors $a^x\bmod n$ into one term per bit, giving a rank-one tensor over $\mathbb Z/n\mathbb Z$ whose factors come from repeated squaring.
3. Primebits use Chinese remainder coordinates to split cyclic convolution and the length-$L$ discrete Fourier transform into independent operations on pairwise-coprime factors of $L$.
4. The Fourier transform of a complex rank-one primebit stays rank one, so sampling frequencies with probabilities proportional to squared amplitudes takes one independent draw per coordinate followed by Chinese remainder reconstruction.
5. Storing positional digits as Chinese remainder coordinates permutes the exponents and changes the cyclic shifts seen by the Fourier transform.
6. Lifting residues to their canonical integers can raise tensor-train rank, as the two-bit unfolding of $2^x\bmod 5$ already has rank two.
7. For an $m$-bit exponent, the Boolean tensor network has bond dimension two and $O(m\log^2 n)$ vertices, with generic contraction costs that can grow exponentially in the graph's treewidth.
8. With a supplied $L$th root of unity $w$ in $\mathbb Z/n\mathbb Z$, the modular Fourier coefficient at $k$ is the geometric sum $\sum_{x=0}^{L-1}(aw^{-k})^x$, computable in $O(\log L)$ modular operations by doubling.
9. For odd $n$ and $L=2^m$, adjoining a formal root with $z^{L/2}=-1$ keeps the whole modular spectrum in a compact factored form.
10. The smallest positive lag where the indicator of $a^x\equiv 1\pmod n$ has nonzero linear autocorrelation is $r$, provided the window includes two hits.
11. A factored clock length known to be a multiple of $r$ can be reduced to the exact order by testing prime-factor removals with modular exponentiation, with an $O(r)$ orbit scan as the general fallback.
12. Shor's frequency probabilities depend on the equality kernel $\rho(x,y)=\mathbf{1}[a^x\equiv a^y\pmod n]/L$, which treats the modular residues as labels.
13. The equality-kernel Fourier distribution is uniform on multiples of $L/r$ when $r\mid L$, and a sufficiently long misaligned clock produces broadened peaks near those multiples.
14. Binary doubling represents the operator sum for each selected equality-kernel probability with $O(\log L)$ shared steps using modular multiplication as the transition.
15. The remaining step is to turn the compact representation of those probabilities into a classical sampler whose runtime is polynomial in $\log L$ and $\log n$.
