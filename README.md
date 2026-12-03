# Coplanar-Axis Dichotomy in SU(2), Non-Abelian Equivariant Transference, Complete ADE Finite Gauge-Subgroup Curvature Chasms, Exact Complete Curvature of K_{n,n}, and Minimal Unweighted K_3/Qutrit Separation

[![Verify Non-Abelian SU(2) ADE Ricci Curvature Chasms](https://github.com/lluiseriksson/nonabelian-su2-ade-ricci-curvature-chasms/actions/workflows/ci.yml/badge.svg)](https://github.com/lluiseriksson/nonabelian-su2-ade-ricci-curvature-chasms/actions/workflows/ci.yml)

**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript `CC-BY-4.0`, Verification Code & Lean 4 Formalization `MIT`  
**Release:** `v1.0.1`

---

## Main Theorems

1. **Theorem 3.1 (Universal $\mathrm{SU}(2)$ Axis-Moment Identity & Coplanar-Axis Dichotomy):**
   For every symmetric weighted unitary Lindblad generator $\mathcal{L}_S(X) = \sum_{s \in S} w(s)(U_s^* X U_s - X)$ on $M_2(\mathbb{C})$ with rotation axes $n_s \in S^2$ and angles $\theta_s \in (0, 2\pi)$:
   $$-\mathcal{L}_S\big|_{\mathfrak{su}(2)} = (\operatorname{Tr} M) I_3 - M, \qquad M = 2\sum_{s\in S} w(s) v_s v_s^T = \sum_{s\in S} w(s)(1 - \cos\theta_s) n_s n_s^T \succeq 0,$$
   identifying the minimal effective Pauli weight as $w_3 = \lambda_{\min}(M)/2$. Consequently, $\kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathcal{L}_S) = \kappa_{\mathrm{CM}}(\mathcal{L}_S) = \lambda_1(\mathcal{L}_S)$ (zero ancilla drop) if and only if the rotation axes $\{n_s\}$ are coplanar ($\det M = 0$). In particular, **every** 2-generator symmetric subset of $\mathrm{SU}(2)$ attains maximal complete entropic curvature $\lambda_1 > 0$.

2. **Theorem 3.2 (Universal Non-Abelian Equivariant Transference):**
   For every finite group $G$ and every ordinary or projective unitary representation $\pi: G \to U(d_\pi)$, the phase-canceling $*$-homomorphism $\Phi(X)(g) = \pi(g) X \pi(g)^*$ proves $\kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathcal{L}_{\pi,S}) \ge \kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathrm{Cay}(G,S))$ and $\alpha_{\mathrm{CMLSI}}(\mathcal{L}_{\pi,S}) \ge \alpha_{\mathrm{CMLSI}}(\mathrm{Cay}(G,S))$, with equality for the left-regular representation $\lambda$.

3. **Theorem 4.1 (Complete ADE / Kleinian Finite $\mathrm{SU}(2)$ Gauge Subgroup Curvature Chasm Classification):**
   A strict chasm occurs if and only if the $\mathrm{SO}(3)$ quotient $G/\{\pm I\}$ is non-abelian:
   - **$A_m$ and $D_4 = Q_8$:** Abelian quotient ($\mathbb{Z}_2\times\mathbb{Z}_2$ for $Q_8$) $\implies$ exact equality (zero chasm).
   - **$D_{n+2}$ ($2D_n / D_n$, $n \ge 3$, faithful in $\mathrm{SO}(3)$):** unbounded $n/2 \to \infty$ ratio ($n$ vs.\ $2 = \kappa_{\mathrm{CM}}^{\mathrm{cb}}(K_{n,n})$) and $0$-vs-positive chasm ($4\sin^2(\pi/(2n)) > 0$ vs.\ $\le 0$ on $C_{2n}$).
   - **$E_6$ (Binary Tetrahedral $2T / A_4$, $|A_4| = 12$):** $\kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathrm{Cay}(A_4, S)) \le \frac{3 - \sqrt{41}}{4} < -\frac{4}{5} < 0 < +1 = \kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathcal{L}_{2T, S})$.
   - **$E_7$ (Binary Octahedral $2O / S_4$, $|S_4| = 24$):** $\kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathrm{Cay}(S_4, S)) \le -1 < 0 < \frac{1}{2} < 2 - \sqrt{2} = \kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathcal{L}_{2O, S})$.
   - **$E_8$ (Binary Icosahedral $2I / A_5$, $|A_5| = 60$):** $\kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathrm{Cay}(A_5, S)) \le -1 < 0 < \frac{3}{4} < 3 - \sqrt{5} = \kappa_{\mathrm{CM}}^{\mathrm{cb}}(\mathcal{L}_{2I, S})$.

4. **Theorems 5.1 & 5.2 (Exact Complete Curvature of $K_{n,n}$ & Minimal Regular $K_3$/Qutrit Separation):**
   - Self-contained cyclic-shift Lieb-concavity proof of $\kappa_{\mathrm{CM}}^{\mathrm{cb}}(K_{n,n}) = 2$ for all $n \ge 2$.
   - Strict separation $\frac{5}{2} = \kappa_{\mathrm{CM}}^{\mathrm{cb}}(K_3) < \frac{27}{10} \le \kappa_{\mathrm{EM}}(K_3) < 3 = \lambda_1(K_3)$ on the unique minimal regular unweighted simple graph $K_3$, implying a strict complete-vs-classical phase-space curvature drop on the unit-weight 2-MUB 1-qutrit torus $K_3 \square K_3$.

## Verification Architecture

- **Layer 1 (Standalone Lean 4.36.0):** `lean/NonAbelianADERicciChasms.lean` + `lean/AuditAxioms.lean` — **18/18 theorems**, zero Mathlib, `-DwarningAsError=true`, `0 sorry`, standard core axioms `[propext, Classical.choice, Quot.sound]` only.
- **Layer 2 (Zero-Float SymPy):** `scripts/verify_nonabelian_ade_chasms.py` + `tests/test_nonabelian_ade_chasms.py` — **`ZERO_FLOAT_AST_CLEAN`**, **4/4 pytest passing**, exact $\mathbb{Q}(\sqrt{D})$ generation of $Q_8/\{\pm I\}, D_3, D_4, A_4, S_4, A_5$ and rational Schur-complement Bakry–Émery matrices, `master_sha256 = 041a7e2173933fdda6cc20f58446b9ca699677e3bf919978bb6c2a036725b047`.
