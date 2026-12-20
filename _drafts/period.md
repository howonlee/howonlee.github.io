
There's a naivety that people often get caught up in when they see the edifice of quantum computing: "What if we could just do quantum computing for a subset of the overall problem when dealing with problems and just do classical computing for the rest?"

In fact, that is already baked into the notion of quantum computing in the first place. 4000 classical bits of memory is so cheap that it's impossible to actually buy as few as 4000 bits: you need to buy like, 2 GB and then do some divisions to figure out how enormously cheap it is. 4000 quality, entangling, error-corrected, non-adiabatic quantum bits is out of the current capability of the human race. Perhaps if a world-power nation-state decided to devote 5% of its GDP to it for a decade, maybe.

So what is the core, ineluctable thing that needs to be done by a quantum system for the most serious quantum problems (that of finding hidden abelian subgroups, chief among them the hidden abelian subgroup of integer factorizations of large semiprime integers)? Period finding. Given a f(x), find T such that f(x) = f(x + T). Trivial when you are allowed to take O(T) computation, but Shor's algorithm doesn't. It takes polylog(T), much, much faster. This, and only this, is the ineluctable quantum magic.

There's a sort of sleight of hand when folks prove the separation between BPP and BQP where the definition of the computation needed to make the separation depends upon the computation itself being a black box. But the grand _thing_ we care about computing the period of in BQP with Shor's algorithm is modular exponentiation, which is very white-box. Ordinary folks implement modular exponentiation all the time. Montgomery's algorithm shows that even the fine details of the implementation matter in practical cases, even.

We present a general polylog(T) algorithm in BPP for period finding for white-box functions with low tensor rank and treedwidth by a definition we will give. We conjecture but do not prove that modular exponentiation can be represented in low tensor rank and treewidth.

- tensor form of function
- FFT
- can also just directly do this shit with primebits
- after you have cheap FFT, do bisection search for a peak

- conjecture
- why conjecture
