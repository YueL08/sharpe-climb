# Cost-aware reference weighting in the joint book

The joint book prices trading cost only through k = cost/hold in the leg problem, so venue fee differences (Orca 4bps vs Raydium 25bps, plus slippage and impact) barely influence which symbols carry the book. This change charges each symbol an explicit fee drag in mu (-1.0 * costs[i] / hold) and raises the reference-book weight REFERENCE from 55 to 80, keeping the result closer to the reference sleeves while tilting exposure toward cheaper pools.

Public-sample backtest (tools/backtest.mjs, 32 paths, in-sample): candidate Sharpe about 6.85 vs head 6.70, delta +0.154, se 0.138, rho 0.990, mean gross 0.569, doubled-cost delta +0.168, deterministic. Neighbouring settings (fee drag 0.5x, REFERENCE 80-110) are also positive on the samples.
