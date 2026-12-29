# Adaptive turnover penalty with a lighter reference anchor (REFERENCE 55 to 38)

## Change

- Lower `REFERENCE` in `strategy/joint-book.js` from 55 to 38.
- After `hold` is computed in `target()`, scale the turnover penalty adaptively by current gross exposure:
  - `level = min(1, max(-1, (grossOf(held) - 0.50) / 0.15))`
  - `penalty = elapsed === 0 ? 0.85 : 1 + 0.2 * level`
  - `k` becomes `(c / hold) * penalty`.

## Local results

- Δ +0.047 (SE 0.073)
- rho 0.996
- gross 0.558
- Double-cost check: +0.011
