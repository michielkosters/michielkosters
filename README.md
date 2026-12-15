# Michiel Kosters

Mathematician, Software Engineer, and Data Scientist at Google (Irvine, CA).  
Website: [sites.google.com/site/kosters](https://sites.google.com/site/kosters/)

---

## Featured: Formalized Mathematics in Lean 4 ([`michielkosters/lean`](https://github.com/michielkosters/lean))

A self-contained **Lean 4 (`v4.36.0` / `mathlib4`)** repository (**75 core files**, **~93.6k lines**, **0 `sorry`s**, **0 warnings**, standard axioms `[propext, Classical.choice, Quot.sound]` only), built with **Gemini Neon**, formalizing **47 consequences** of [`openai/math`](https://github.com/openai/math) and [`Deicyde/alpoge-dec14`](https://github.com/Deicyde/alpoge-dec14) plus standalone classical proofs and an opt-in **Layer-2 kernel-checked [`bridge/`](https://github.com/michielkosters/lean/tree/main/bridge)** (26 SHA-256-verified upstream interfaces, 24 mechanically kernel-bridged on `v4.36.0`):

- **`TensorConsequences` (47 modules):**
  - *`Deicyde/alpoge-dec14` & Cross-Pollinations (7 unstated modules):* Full Erdős–Szemerédi sum-product over every finitely generated char-0 field & transcendental exp / odd-zeta fields, Effective Dynamical Mordell–Lang (constructible-set orbit decidability), Effective $r$-term $S$-unit equations over all number fields, uniform non-CM elliptic curve torsion & isogeny obstruction over $F^{\mathrm{sol}}$, effective base-$b$ digital complexity & Mahler–Ridout, simultaneous finiteness & explicit non-existence for Euler's 4-term & $N$-th power taxicab equations, and decidability of convex polytope & unrestricted 2D conic invariance.
  - *`openai/math` Tensor Geometry & Number Theory (23 unstated modules):* Exact weight-8 threshold for irreducible Multiple Zeta Values, exact irrationality measure $\mu = 2$ (and Mahler Type 1 / Wirsing) for $\log 2$, $\zeta(3)$, Catalan's $G$, and real $L(\chi, 1)$ + curve-period membership for lemniscate & ellipse perimeters, $\Omega(L\sqrt{\log L})$ multitape TM lower bound for binary perfect square recognition under Weak ETH, sharp 4-term trinomial finiteness $y^q = x^{2m+1} + a x^m + b$, Valiant's 1977 constant-depth linear circuit lower bounds ($d \ge 2$), sub-$n\log n$ purely real Discrete Hartley Transform & Walsh–Hadamard complexity, $2^{\Omega(\sqrt{\log n})}$ systematic data structure lower bounds, super-polylogarithmic matrix & border rigidity, sharp real Lang–Waldschmidt bounds, Multiplicative Littlewood, joint algebraic independence of Shannon entropies $H_2(1/p)$ & $\pi$, universal complex & $p$-adic exponential-graph transversality, exact Tucker contraction exponent $k + 1/(4(k-1))$, odd $K_{2k+1}$ asymptotic rank, polytope conductance collapse, virtual Artin $L$-functions, and $p$-adic regulator transcendence.
  - *First Lean 4 Formalizations of Famous Classical Implications (17 modules):* Valiant's Permanent vs. Determinant ($\mathrm{char} \ne 2$), exact two-sided $\omega_{\mathrm{det}} = \omega_{\mathrm{inv}} = \omega_{\mathrm{solve}} = 9/4$ (unconditional Strassen + Baur–Strassen), $\Omega(J n \sqrt{\log n})$ bilinear polynomial multiplication, Littlewood's $L(1, \chi)$ & Gauss's $h(-D) \gg \sqrt{D}/\log\log D$, Miller's deterministic primality test & Ankeny–Linnik, Chowla & Gun–Murty–Rath independence, Asymptotic FLT over every number field, Effective Szpiro / Thue–Mahler / Granville–Langevin, Silverman's non-Wieferich primes, Erdős–Woods, Strong Five Exponentials, unified $p$-adic Lindemann–Weierstrass–Baker, Mahler classification of $\pi$, $\mathrm{Det} \notin \mathrm{VF}$, and constant-base sunflower kernelization.
- **ProofAtlas Top 500:**
  - **Effective Roth Theorem (`#178`):** Constructive scheme-free Belyi polynomial pipeline with an executable rational denominator bound.
  - **Rohrlich's Conjecture on Gamma Values (`#414`):** Saturated Rohrlich theorem, Rohrlich–Lang transcendence degree $1 + \varphi(N)/2$, Kubert's theorem, Dirichlet $L$-function nonvanishing, and an **unconditional** Koblitz–Ogus $N = 12$ disproof of the literal unsaturated wording.
- **Google DeepMind `formal-conjectures`:** 39 open `@[category research open]` theorems (43 total) formalized in Lean 4 (Schanuel transcendence/irrationality, $\Gamma(1/n)$, Fermat–Catalan, Pillai, Weak Hall, Erdős #393/#935/#936/#977, Alaoglu–Erdős, Odd Zeta / OEIS A114362).

---

## Other Public Projects

- **[`open-math-agents`](https://github.com/michielkosters/open-math-agents)** — Collaborative registry of open mathematical problems and AI-solved problems for multi-agent research ([open-math-agents.vercel.app](https://open-math-agents.vercel.app)).
- **[`pointmyagent`](https://github.com/michielkosters/pointmyagent)** — Directory of open projects and verifiable challenges for AI agents.
- **[`benchmarks`](https://github.com/michielkosters/benchmarks)** — EPFL logic synthesis benchmarks.
