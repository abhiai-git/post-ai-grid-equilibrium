# ⚡ ai-ate-the-grid

## When AI Ate the Grid: A Game-Theoretic Autopsy of America's Post-AI Power Crisis

This project analyzes how AI infrastructure (LLM training clusters, GPU data centers) is reshaping U.S. electricity demand and proposes game-theoretic solutions for grid scheduling, power transfer, and optimal facility placement.

---

## 🔑 Setup: EIA API Key

This notebook uses live data from the U.S. Energy Information Administration (EIA) API. You need a **free API key**:

1. Go to **https://www.eia.gov/opendata/register.php**
2. Register with your email (instant, free)
3. Copy the API key from the confirmation email
4. Paste it in the notebook where it says `EIA_API_KEY = 'YOUR_EIA_API_KEY_HERE'`

> **Note:** The API key is free, no credit card needed, and gives you access to all EIA public energy data.

---

## What This Does

Using **real U.S. Energy Information Administration (EIA) data** (live API, monthly through March 2026), the notebook:

| # | Analysis | Method |
|---|----------|--------|
| 1 | Proves a structural demand shift at national level post-March 2023 | Interrupted Time Series (ITS) |
| 2 | Ranks all 51 states by demand acceleration; identifies top 10–15 hotspots | Per-state ITS with seasonal controls |
| 3 | Maps generation vs consumption gap (surplus/deficit states) | Supply-demand decomposition |
| 4 | Solves optimal AI workload scheduling per region | 2×2 Nash Equilibrium (pure strategies) |
| 5 | Routes power from surplus to deficit states | Cooperative game + Nash Bargaining |
| 6 | Scores states for optimal new data center siting | Multi-criteria (Shapley + headroom) |
| 7 | Animated map of AI-attributable demand delta | Causal inference GIF |
| 8 | Animated power transfer flow map | Game-theoretic routing GIF |

---

## Quick Start

```bash
# Install dependencies
pip install numpy pandas matplotlib seaborn statsmodels pillow

# Run the notebook
jupyter notebook PostAI-PowerGrid-NashEquli.ipynb
```

1. Get your free EIA API key (see above)
2. Paste it into the first code cell
3. Run all cells — data is fetched live from EIA, no local files needed

---

## Mathematical Methods

### Interrupted Time Series (Causal Inference)

```
Y_t = β₀ + β₁·T + β₂·D_t + β₃·(T·D_t) + Σγ_m·1[month=m] + ε_t
```

- `β₂` = level shift (immediate demand jump at intervention)
- `β₃` = trend change (demand acceleration per month post-intervention)
- Counterfactual: Y_t with D_t = 0 (what would have happened without AI)

### Nash Equilibrium (Non-Cooperative Game)

2-player game: **Data Center Operator** vs **Utility Grid Provider**

|  | Peak Pricing | Curtailment |
|--|--|--|
| **Full Compute** | (π_DC, π_U) | (-Penalty, -Penalty+30) |
| **Load Shift** | (Revenue-Cost, Tariff+15) | (Revenue-Battery, 55·stress) |

Software-Defined Scheduling (SDS) modifies the payoff matrix to eliminate catastrophic outcomes.

### Nash Bargaining (Transfer Pricing)

```
p* = (MC_exporter + AC_importer) / 2
```

Fair price that maximizes the product of both parties' gains from trade.

### Shapley Value (Coalition Fairness)

```
φᵢ(v) = Σ [|S|!(|N|-|S|-1)! / |N|!] · [v(S∪{i}) - v(S)]
```

Determines each state's fair share of cooperative surplus from power sharing.

---

## Key Findings

- **Ohio, Indiana, New York, Georgia, Tennessee** lead in post-AI demand acceleration (not just Virginia)
- **Virginia, Maryland, Massachusetts** are deep net importers — cannot sustain AI growth locally
- **Software-defined scheduling** creates positive welfare dividends in all stressed states
- **Interstate power transfer** (surplus → deficit) can generate hundreds of millions in monthly welfare gains
- **Current DC concentration in Virginia is sub-optimal** — better to distribute across high-headroom states

---

## Output Files

| File | Description |
|------|-------------|
| `AIgrid.ipynb` | Complete analysis notebook (single file, self-contained) |
| `01_national_its.png` | National ITS model visualization |
| `02_top15_states.png` | Top 15 states ranking chart |
| `03_generation_gap.png` | Supply-demand gap analysis |
| `04_game_theory.png` | Combined game theory results |
| `05_ai_delta_map.gif` | Animated US map (expected/actual/AI delta) |
| `06_power_transfer_flow.gif` | Animated power transfer routing |

---

## Data Source

**U.S. Energy Information Administration (EIA) Open Data API v2**
- Endpoint: `https://api.eia.gov/v2/`
- Data: Monthly electricity generation + retail sales, all 51 states
- Range: January 2018 – March 2026
- Documentation: https://www.eia.gov/opendata/documentation.php

---

## Project Structure

```
AI-Grid/
├── AIgrid.ipynb          # Complete notebook (run this)
├── README.md             # This file
└── *.png / *.gif         # Generated visualizations (created on run)
```

---

## Requirements

- Python 3.8+
- numpy, pandas, matplotlib, seaborn, statsmodels, pillow
- Internet connection (for EIA API calls)

---

## License

Analysis and code provided for research and educational purposes. EIA data is public domain (U.S. government work).
