# Michiel Kosters

Mathematician, Software Engineer, and Data Scientist at Google (Irvine, CA).  
Website: [sites.google.com/site/kosters](https://sites.google.com/site/kosters/)

---

## Featured: Causal World Models in JEPA ([`michielkosters/jepa`](https://github.com/michielkosters/jepa))

A minimal, mathematically grounded two-paper program (built with **Gemini Neon**) targeting the **Predictability–Controllability** and **History–Leakage** dilemmas in **decoder-free, reward-free, slot-free, EMA-free Joint-Embedding Predictive Architectures (JEPAs)**:

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/michielkosters/ace-jepa">
        <img src="https://raw.githubusercontent.com/michielkosters/ace-jepa/main/paper/ace_jepa_demo.gif" width="100%" alt="ACE-JEPA 3D OGBench-Cube + DAVIS-2017 Demo" />
      </a>
      <br />
      <b>Paper 1: <a href="https://github.com/michielkosters/ace-jepa">ACE-JEPA</a> (MDPs)</b>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/michielkosters/bace-jepa">
        <img src="https://raw.githubusercontent.com/michielkosters/bace-jepa/main/paper/drone_ring_hunter_30fps.gif" width="100%" alt="BACE-JEPA Behind-Pillar Belief Tracking Demo" />
      </a>
      <br />
      <b>Paper 2: <a href="https://github.com/michielkosters/bace-jepa">BACE-JEPA</a> (POMDPs)</b>
    </td>
  </tr>
</table>

- **[`ACE-JEPA`](https://github.com/michielkosters/ace-jepa) (Paper 1 — Tier 1 + Tier 2 in MDPs):** Compact drop-in solving the *Predictability–Controllability Dilemma* via counterfactual action InfoNCE through the frozen predictor's energy + self-gated Gaussian IB (`1.000 / 1.000 / 0.000` LG-MDP, `4.16×` Tier-2 on `Push-T 224×224`, `2.83×` `LeWM` on `OGBench-Cube + DAVIS-2017`, `2.54×` `LeWM` on real-world `DROID 224×224`).
- **[`BACE-JEPA`](https://github.com/michielkosters/bace-jepa) (Paper 2 — Tier 1 + Tier 2 + Tier 3 in POMDPs):** Compact drop-in solving the *History–Leakage Dilemma* and *Catastrophic Action-Leakage* (`33,500×` pixel-sensitivity collapse) via strictly action-free observation targets + 1-line Residual Belief (`R²(u)=0.951` hidden gain, `42.2%` visual MPC vs `0.5%` `Pixel-RSSM` & `1.0%` `RNN-LeWM`, `3.3×` occluded arm tracking on real-world `DROID 224×224`, monotonic $H=12$ scaling & closed-loop policy confounding).
- **Live 30-FPS Project Page & Hub:** [**`michielkosters.github.io/jepa`**](https://michielkosters.github.io/jepa/) · [`michielkosters/jepa`](https://github.com/michielkosters/jepa)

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
