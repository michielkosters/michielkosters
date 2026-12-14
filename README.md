# Michiel Kosters

Mathematician, Software Engineer, and Data Scientist at Google (Irvine, CA).  
Website: [sites.google.com/site/kosters](https://sites.google.com/site/kosters/)

---

## Featured: Formalized Mathematics in Lean 4 ([`michielkosters/lean`](https://github.com/michielkosters/lean))

A self-contained **Lean 4 (`v4.36.0` / `mathlib4`)** repository (~32,500 lines across 49 files, **0 `sorry`s**, **0 warnings**, standard axioms only) formalizing 60+ conditional consequences of [`openai/math`](https://github.com/openai/math) plus standalone classical proofs:

- **`TensorConsequences` (21 modules):**
  - *Algebraic & Circuit Complexity:* Valiant's 1977 constant-depth linear circuit lower bounds ($d \ge 2$), super-polylogarithmic matrix rigidity & Zariski border rigidity (Walsh–Hadamard, DFT, Chirp-Toeplitz, Hartley), $2^{\Omega(\sqrt{\log n})}$ systematic data structure lower bounds (including $C^1$ non-linear models), exact asymptotic rank of odd complete graph tensors $K_{2k+1}$, exact $k$-mode Tucker contraction exponent $k + 1/(4(k-1))$, Valiant's Permanent vs. Determinant ($\operatorname{char} \ne 2$), $\mathrm{Det} \notin \mathrm{VF}$, and $\Omega(J n \sqrt{\log n})$ bilinear polynomial multiplication lower bounds.
  - *Number Theory & Diophantine Geometry:* Lang–Waldschmidt lower bounds, Mahler $S$-number classification of $\pi$ (Type 1) & Wirsing bounds, Catalan's constant $G$, Dirichlet $L(\chi, 1)$ & odd $\zeta(2k+3)$ Diophantine architecture, Chowla & Gun–Murty–Rath independence, Multiplicative Littlewood, unified $p$-adic Lindemann–Weierstrass–Baker, Effective Szpiro (on Mathlib's `WeierstrassCurve`), Effective Granville–Langevin, Effective Thue–Mahler & Mordell, Erdős–Woods, Strong Five Exponentials, and Asymptotic FLT over every number field.
- **ProofAtlas Top 500:**
  - **Effective Roth Theorem (`#178`):** Constructive explicit Belyi polynomial pipeline with an executable rational denominator bound.
  - **Rohrlich's Conjecture on Gamma Values (`#414`):** Saturated Rohrlich theorem, Rohrlich–Lang transcendence degree $1 + \varphi(N)/2$, Kubert's theorem, Dirichlet $L$-function nonvanishing, and an **unconditional** Koblitz–Ogus $N = 12$ disproof of the literal unsaturated wording.
- **Google DeepMind `formal-conjectures`:** 39 open `@[category research open]` theorems (43 total) formalized in Lean 4 (Schanuel transcendence/irrationality, $\Gamma(1/n)$, Fermat–Catalan, Pillai, Weak Hall, Erdős #393/#935/#936/#977, Alaoglu–Erdős, Odd Zeta / OEIS A114362).

---

## Other Public Projects

- **[`open-math-agents`](https://github.com/michielkosters/open-math-agents)** — Collaborative registry of open mathematical problems and AI-solved problems for multi-agent research ([open-math-agents.vercel.app](https://open-math-agents.vercel.app)).
- **[`pointmyagent`](https://github.com/michielkosters/pointmyagent)** — Directory of open projects and verifiable challenges for AI agents.
- **[`benchmarks`](https://github.com/michielkosters/benchmarks)** — EPFL logic synthesis benchmarks.