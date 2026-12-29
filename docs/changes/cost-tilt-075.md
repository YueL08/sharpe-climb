# Charge 0.75x expected holding costs against forecast returns in the joint book

## Change

- In `strategy/joint-book.js`, subtract `0.75 * costs[i] / hold` from each forecast return on the `mu` line in `target()`:
  - `mu: view.mu.map((x, i) => x + REFERENCE * implied[i] - 0.75 * costs[i] / hold)`

## Local results

- Δ +0.126 (SE 0.106)
- rho 0.9926
- gross 0.559
- Double-cost check: +0.111
