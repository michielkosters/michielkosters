# Michiel Kosters

Mathematician, Software Engineer, and Data Scientist at Google (Irvine, CA).  
Website: [sites.google.com/site/kosters](https://sites.google.com/site/kosters/)

---

## Featured: Formalized Mathematics in Lean 4 ([`michielkosters/lean`](https://github.com/michielkosters/lean))

A self-contained **Lean 4 (`v4.36.0` / `mathlib4`)** repository (**79 core files**, **~99.5k lines**, **0 `sorry`s**, **0 warnings**, standard axioms `[propext, Classical.choice, Quot.sound]` only), built with **Gemini Neon**, formalizing **51 consequences** of [`openai/math`](https://github.com/openai/math) and [`Deicyde/alpoge-dec14`](https://github.com/Deicyde/alpoge-dec14) plus standalone classical proofs and an opt-in **Layer-2 kernel-checked [`bridge/`](https://github.com/michielkosters/lean/tree/main/bridge)** (29 SHA-256-verified upstream interfaces, 27 mechanically kernel-bridged on `v4.36.0`):

- **`TensorConsequences` (51 modules):**
  - *`Deicyde/alpoge-dec14` & Cross-Pollinations (10 unstated modules):* Uniform Effective FLT (zero exceptions), Rational Catalan & All-Degree Hall over all number fields; uniform finiteness of Fermat & hyperelliptic curves over infinite-transcendence-degree MZV, prime-log & exponential fields; decidability of Full LTL & Büchi $\omega$-Regular Model Checking, Effective Dynamical Mordell–Lang, and convex polytope / 2D conic invariance for linear dynamical systems; full Erdős–Szemerédi sum-product over every finitely generated char-0 field & transcendental period fields; effective $r$-term $S$-unit equations over all number fields; uniform non-CM elliptic curve torsion & isogeny obstruction over $F^{\mathrm{sol}}$; effective base-$b$ digital complexity & Mahler–Ridout; and Euler's 4-term & $N$-th power taxicab non-existence.
  - *`openai/math` Tensor Geometry & Number Theory (24 unstated modules):* Reciprocal Beal (generalizing Lenstra 1992), asymmetric Egyptian-fraction obstruction, irreducible power quadratics & elliptic 2-torsion (Family 385), Exact weight-8 threshold for irreducible Multiple Zeta Values, exact irrationality measure $\mu = 2$ (and Mahler Type 1 / Wirsing) for $\log 2$, $\zeta(3)$, Catalan's $G$, and real $L(\chi, 1)$ + curve-period membership for lemniscate & ellipse perimeters, $\Omega(L\sqrt{\log L})$ multitape TM lower bound for binary perfect square recognition under Weak ETH, sharp 4-term trinomial finiteness $y^q = x^{2m+1} + a x^m + b$, Valiant's 1977 constant-depth linear circuit lower bounds ($d \ge 2$), sub-$n\log n$ purely real Discrete Hartley Transform & Walsh–Hadamard complexity, $2^{\Omega(\sqrt{\log n})}$ systematic data structure lower bounds, super-polylogarithmic matrix & border rigidity, sharp real Lang–Waldschmidt bounds, Multiplicative Littlewood, joint algebraic independence of Shannon entropies $H_2(1/p)$ & $\pi$, universal complex & $p$-adic exponential-graph transversality, exact Tucker contraction exponent $k + 1/(4(k-1))$, odd $K_{2k+1}$ asymptotic rank, polytope conductance collapse, virtual Artin $L$-functions, and $p$-adic regulator transcendence.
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
