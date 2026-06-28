# The Half-Life of Mispricing

*Structural identification of short-horizon reversal from the information-coefficient surface.*

`WORKING PAPER · PRELIMINARY · COMMENTS WELCOME` — JEL G12 · G14 · C58

## Overview

This repository contains a single, self-contained interactive working paper: an *explorable* quantitative-finance document, not a project you build or compile. Everything — the math rendering, the interactive charts, the simulation results, and the full paper text — is bundled into one HTML file you open in a browser.

The research question: **where does short-horizon (residual) reversal profitability come from, and can we read its structural drivers directly off data?** The paper argues yes. It derives a closed-form expression for the cross-sectional information coefficient (IC) of a residual reversal signal under a *permanent–transitory–microstructure* model of idiosyncratic prices. The shape of the resulting `IC(L, h)` surface — across formation window `L` and holding horizon `h` — identifies four structural parameters, most notably the **mean-reversion half-life of mispricing**. The framework reframes short-horizon reversal as *measured liquidity-provision compensation*, yielding sharp, falsifiable cross-sectional predictions. The intended audience is quant practitioners and PMs.

## The model

Idiosyncratic prices are decomposed into three components:

- `q` — a **permanent** (informed) random walk with innovation variance `σ²ε`
- `u` — a **transitory** stationary AR(1) mispricing component, `Cov(uₜ, uₜ₊ₖ) = τ²ρ^|k|`
- `m` — i.i.d. **bid–ask bounce** (Roll model), on close prices only, with variance `σ²ₘ`

Under this model, the covariance between the reversal signal over formation window `L` and the bounce-free (open-to-open) forward return over horizon `h` **factorizes**:

```
Cov(S⁽ᴸ⁾, R⁽ʰ⁾) = τ²·ρ^g·(1 − ρ^L)·(1 − ρ^h)
```

giving the closed-form IC surface

```
IC(L, h; θ) = τ²·ρ^g·(1 − ρ^L)·(1 − ρ^h)
              ─────────────────────────────────────────────────────
              √{ [L·σ²ε + 2τ²(1 − ρ^L) + 2σ²ₘ] · [h·σ²ε + 2τ²(1 − ρ^h)] }
```

**Symbols.**

| Symbol | Meaning |
| --- | --- |
| `ρ` | AR(1) reversion coefficient (`0 ≤ ρ < 1`) |
| `τ²` | transitory (mispricing) variance |
| `σ²ε` | permanent (informed) innovation variance |
| `σ²ₘ` | microstructure / bid–ask bounce variance |
| `g` | execution gap between formation and holding (typically `1`) |
| `L`, `h` | formation window and holding horizon |

**Derived quantities.** The mean-reversion rate is `κ = −ln ρ`, giving **half-life = ln 2 / κ**. The **permanent (informed) share** is `φ = σ²ε / (σ²ε + τ²) ∈ [0, 1]`.

**Headline results.**

- Reversal IC against a bounce-free (open-to-open) return is **positive if and only if** a stationary mean-reverting component exists. The numerator vanishes iff `τ² = 0` or `ρ = 1`: permanent innovations and i.i.d. bid–ask bounce contribute **exactly zero** to the covariance numerator.
- The surface's *shape* identifies the structure: curvature in `(L, h)` pins `ρ` (hence the half-life), the level pins `τ²`, denominator growth pins `σ²ε`, and `σ²ₘ` enters the formation denominator only (most weakly identified from the open-to-open surface alone).
- `ρ` and the ratio `φ` are functions of surface shape and are recovered cleanly (relative dispersion ≈ 5% and 8%); the individual variance levels are unbiased but imprecise (>40%).
- **Monte Carlo validation:** on simulated panels of `N = 300` securities × `T = 1800` days, with true `θ₀ = (ρ, τ², σ²ε, σ²ₘ) = (0.85, 1.0, 3.0, 0.5)` — a **4.27-day half-life** and **permanent share φ = 0.75** — across 24 replications: `ρ` recovers to 0.847 (bias −0.003), half-life 4.27 → 4.44 days (bias +0.18), and `φ` 0.75 → 0.744 (bias −0.006).
- **Falsifiable predictions:** net reversal profitability is *decreasing* in the estimated permanent share `φ̂` (H1), *hump-shaped* in liquidity / ADV deciles (H2), and in stress regimes `ρ̂` rises toward one (slower reversion) while `τ̂²` rises (H3).

Estimation uses a diagonal minimum-distance / GMM criterion (inverse-bootstrap-variance-weighted) over a 6×6 grid `L, h ∈ {1, 2, 3, 5, 10, 21}`, with stationary block-bootstrap inference, a rank-one over-identifying restriction test (J-statistic / rank test), and an auxiliary close-to-close moment to pin down `σ²ₘ`.

## Features

The document has three top-level tabs:

- **Model Explorer** — tune the four structural parameters via sliders (`ρ`, `τ²`, `σ²ε`, `σ²ₘ`, plus the execution gap `g`) and watch the `IC(L, h)` surface deform in real time. Toggle the **holding-return construction** between `open→open` and `close→close`.
- **IC(L, h) surface** — an interactive 3D surface (drag to rotate, scroll to zoom) showing the information coefficient across formation window and holding horizon.
- **Closed-form display** — the live equation evaluated at the current `θ`, with the structural reversal covariance numerator `τ²ρ^g(1−ρ^L)(1−ρ^h)` and a validation status badge.
- **Metric cards** — four computed values update live: reversion half-life (days), permanent share `φ`, reversion speed `κ`, and Peak IC with its location `(L*, h*)`.
- **Monte Carlo** — parameter-identification results from 24 simulated replications (`N = 300` × `T = 1800`), with a true-vs-estimated results table and two charts: identification precision (relative std. dev.) and estimate-vs-truth normalized to 1.0 with ±1 std. dev. error bars.
- **Full Paper** — the complete working paper text embedded inline, including the bibliography.

## Running it

This is a **single, self-contained HTML file**. To use it:

1. Download or clone the repository.
2. Open **`Reversal Lab.html`** in any modern web browser (Chrome, Firefox, Edge, Safari).

That's it — **no build step, no install, no package manager, no server, and no internet connection required.** All libraries, fonts, and assets are embedded directly in the file (gzip-compressed and base64-encoded, then self-unpacked in the browser); there are no CDN or external dependencies. **JavaScript must be enabled** for the interactive surface, simulations, and math rendering to work.

## Tech

Based on what is embedded in the file:

- **UI:** React (with ReactDOM), transpiled in-browser via Babel; supplementary Vue components; Ant Design (antd) components.
- **Data visualization:** D3 and Plotly (via `Plotly.react`) for the interactive 3D IC surface and Monte Carlo charts.
- **Math rendering:** KaTeX, embedded inline (no CDN dependency).
- **Fonts:** IBM Plex Mono (embedded as woff2), with system fonts for UI chrome.
- **Self-unpacking bundler:** a custom `__bundler` mechanism reads a `manifest` / `template` / `ext_resources` set of `<script>` tags, decompresses gzip-compressed, base64-encoded assets in the browser (`DecompressionStream` + `atob`, with a fallback path), and mounts the app. The bundle was produced with a Vite-based toolchain.
- **Distribution:** one self-contained HTML file (~3.7 MB) with a splash/unpacking UI; no external CDN dependencies.

## Repository structure

```
.
├── Reversal Lab.html   # the entire interactive working paper (self-contained, ~3.7 MB)
└── .gitignore
```

## References

The paper cites the following works:

- Bailey, D., & López de Prado, M. (2014). *The deflated Sharpe ratio.* Journal of Portfolio Management 40(5), 94–107.
- Campbell, J. Y., Grossman, S. J., & Wang, J. (1993). *Trading volume and serial correlation in stock returns.* QJE 108(4), 905–939.
- Da, Z., Liu, Q., & Schaumburg, E. (2014). *A closer look at the short-term return reversal.* Management Science 60(3), 658–674.
- Grossman, S. J., & Miller, M. H. (1988). *Liquidity and market structure.* Journal of Finance 43(3), 617–633.
- Hansen, L. P. (1982). *Large sample properties of GMM estimators.* Econometrica 50(4), 1029–1054.
- Jegadeesh, N. (1990). *Evidence of predictable behavior of security returns.* Journal of Finance 45(3), 881–898.
- Khandani, A. E., & Lo, A. W. (2011). *What happened to the quants in August 2007?* Journal of Financial Markets 14(1), 1–46.
- Lehmann, B. N. (1990). *Fads, martingales, and market efficiency.* QJE 105(1), 1–28.
- Lo, A. W., & MacKinlay, A. C. (1990). *When are contrarian profits due to overreaction?* RFS 3(2), 175–205.
- Nagel, S. (2012). *Evaporating liquidity.* Review of Financial Studies 25(7), 2005–2039.
- Newey, W. K., & West, K. D. (1987). *A simple, positive semi-definite HAC covariance matrix.* Econometrica 55(3), 703–708.
- Politis, D. N., & Romano, J. P. (1994). *The stationary bootstrap.* JASA 89(428), 1303–1313.
- Roll, R. (1984). *A simple implicit measure of the effective bid–ask spread.* Journal of Finance 39(4), 1127–1139.
- So, E. C., & Wang, S. (2014). *News-driven return reversals.* JFE 114(1), 20–35.

---

*Note: `Reversal Lab.html` is a bundled, self-unpacking artifact — the readable source is decompressed and assembled in the browser at load time.*
