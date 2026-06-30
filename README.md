<img width="1500" height="750" alt="ranking_lambda_u26" src="https://github.com/user-attachments/assets/c14b3a8d-f9a3-462c-a285-dfe7da37d702" />
# AFCON 2023 — Stochastic Tactical Scouting Report

> **Absorbing Markov Chains + Poisson Processes**  
> *Stochastic Project | Sports Data Science*

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Stochastic Modelling — Concepts & Rationale](#2-stochastic-modelling--concepts--rationale)
   - [2.1 Algorithm Overview](#21-what-is-the-main-idea-of-the-algorithm--simulation)
   - [2.2 Why Is This a Random Process?](#22-why-does-this-represent-a-random-process)
3. [Data Pipeline](#3-data-pipeline)
4. [Ranked Results](#4-ranked-results)
5. [Visualisations & Interpretations](#5-visualisations--interpretations)
6. [Player Profiles Summary](#6-player-profiles-summary)
7. [Project Conclusion](#7-project-conclusion)

---

## 1. Introduction

This report presents a data-driven scouting analysis of the **2023 Africa Cup of Nations (AFCON 2023)**. The objective is to identify high-potential **Under-26 midfielders** using two complementary stochastic models:

- **Absorbing Markov Chains** — ball progression
- **Poisson Processes** — creative consistency

All event data is sourced from **StatsBomb's open data repository** via the `statsbombpy` library. The tournament covers **52 matches** (Competition ID 1267, Season ID 107).

---

## 2. Stochastic Modelling — Concepts & Rationale

### 2.1 What Is the Main Idea of the Algorithm / Simulation?

The pipeline combines two classical probability models, each capturing a different dimension of midfield quality:

---

#### A) Absorbing Markov Chain — Ball Progression Score (BPS)

The football pitch is divided into three longitudinal thirds:

| Zone | Definition |
|------|-----------|
| **D3** | Defensive third (x < 40 m) |
| **M3** | Middle third (40 m ≤ x < 80 m) |
| **A3** | Attacking third (x ≥ 80 m) |

Each pass by a midfielder maps to a **state transition**. If the pass is incomplete, it enters the absorbing state `Turnover`; if it directly creates a shot it enters `Shot`. These two states are **absorbing** — once entered, the chain ends.

The **5×5 transition matrix** `P` is estimated from observed pass counts. It is partitioned into:

- A **3×3 transient sub-matrix** `Q` (D3/M3/A3 → D3/M3/A3)
- A **3×2 absorption sub-matrix** `R` (D3/M3/A3 → Shot/Turnover)

The **fundamental matrix**:

$$N = (I - Q)^{-1}$$

gives the expected number of times the chain visits each transient state before absorption.

The **absorption probability matrix**:

$$B = N \times R$$

tells us, for each starting zone, the probability of eventually reaching each absorbing state.

> **BPS** is defined as `B[M3, Shot]` — the probability that a possession starting in the middle third ultimately ends in a shot. This is a single scalar summarising how *dangerous* a player's ball progression is from midfield.

---

#### B) Poisson Process — Creative Rate λ (lambda)

Key passes (shot assists + goal assists) are modelled as events arriving at a constant average rate **λ** per match. Under the Poisson assumption, the probability of observing *k* key passes in a match is:

$$P(X = k) = \frac{\lambda^k \cdot e^{-\lambda}}{k!}$$

Lambda is estimated as:

$$\lambda = \frac{\text{total\_key\_passes}}{\text{matches\_played}}$$

$$P(X \geq 1) = 1 - e^{-\lambda}$$

is the probability the player provides **at least one key pass** in a given match — a direct measure of creative consistency.

---

#### C) Composite Score

Both metrics are normalised against an **elite benchmark** (Manchester City's average midfield BPS = 0.42, λ = 2.10) and combined with a **60/40 weighting**:

$$\text{Composite} = 0.6 \times \min\!\left(\frac{\text{BPS}}{0.42},\ 1.0\right) + 0.4 \times \min\!\left(\frac{\lambda}{2.10},\ 1.0\right)$$

---

### 2.2 Why Does This Represent a Random Process?

Football is inherently stochastic — the outcome of any individual pass or attack cannot be predicted with certainty. The two models capture this uncertainty in mathematically rigorous ways:

**Markov Chain (memoryless randomness):**

The Markov property states that the probability of the next state depends only on the *current* state, not on the history of states that preceded it. In football, this is a reasonable approximation: given that the ball is currently in the middle third, the probability of the next event (advance to A3, lose possession, or create a shot) does not depend on how the ball arrived in M3. Each pass outcome is a random draw from the empirical transition distribution, making the entire possession chain a **random walk** over the state space.

The absorption probabilities computed by `B = N × R` represent long-run expected frequencies over many such random chains. They are not deterministic predictions for a single possession, but **probabilistic statements about what will happen on average** — exactly the kind of insight useful for scouting.

**Poisson Process (random event arrivals):**

The Poisson process models the number of rare, independent events (key passes) in a fixed interval (one match). The key assumptions are:

1. Events occur at a **constant average rate** λ.
2. Events in non-overlapping intervals are **independent**.
3. The probability of two events occurring simultaneously is **negligible**.

In practice, key passes satisfy these conditions reasonably well: they are relatively rare (0–3 per match), they arise from independent situations in the game, and the rate is stable across matches for a given player. The Poisson model therefore gives a principled distribution over the number of key passes a player might produce, enabling probability statements such as P(X ≥ 1) that are **directly actionable** for scouts and coaches.

---

## 3. Data Pipeline

```
Step 1 — Extraction
  ├── StatsBomb API → 52 match IDs
  ├── Lineup data parsed to identify midfielders (285 unique players)
  ├── Pass events extracted for all identified midfielders (21,273 pass rows)
  └── Each pass enriched with zone labels (D3/M3/A3) from x-coordinates

Step 2 — Under-26 Age Filter
  ├── Curated age lookup (Transfermarkt, ages at Jan 2024) maps player IDs to ages
  └── 4 midfielders aged ≤26 with non-zero BPS and lambda remain on the shortlist

Step 3 — Model Computation
  ├── Markov chain computed per player; minimum 15 valid pass rows required
  ├── Poisson lambda computed from key-pass totals and matches played
  └── Players with both BPS=0 AND lambda=0 excluded (zero tactical signal)

Step 4 — Ranking
  └── Composite score computed and players ranked descending
```

---

## 4. Ranked Results

| Rank | Player | Age | M | Acc% | KP | BPS | λ (lambda) | P(≥1) | Score |
|:----:|--------|:---:|:-:|:----:|:--:|:---:|:----------:|:-----:|:-----:|
| 🥇 1 | Teboho Mokoena | 23 | 7 | 78.9% | 11 | 0.1000 | 1.5714 | 0.7923 | **0.4421** |
| 🥈 2 | S. Sithole | 22 | 7 | 85.5% | 3 | 0.0788 | 0.4286 | 0.3486 | 0.1941 |
| 🥉 3 | Frank Onyeka | 24 | 7 | 82.7% | 2 | 0.0491 | 0.2857 | 0.2485 | 0.1246 |
| 4 | I. Sangare | 26 | 6 | 84.0% | 1 | 0.0273 | 0.1667 | 0.1535 | 0.0708 |

> **Column Key:** M = Matches Played · Acc% = Pass Accuracy · KP = Key Passes · BPS = Ball Progression Score · P(≥1) = Probability of ≥1 Key Pass per match · Score = Composite Score

---

## 5. Visualisations & Interpretations

### Chart 1 — Ball Progression Score (BPS)

**Interpretation:**  
Teboho Mokoena leads all U-26 midfielders with a **BPS of 0.1000**, meaning that when he receives the ball in the middle third (M3), there is a **10% probability** the possession chain ends in a shot. While all four players fall below the Man City benchmark of 0.42 — reflecting the gap between AFCON and elite club football — Mokoena is clearly the standout progressive passer. Ibrahim Sangare records the lowest BPS (0.0273), consistent with his deeper, ball-recycling role.

---

### Chart 2 — Poisson Rate (λ)

**Interpretation:**  
Mokoena again leads with **λ = 1.57 key passes per match**, giving him a **P(X ≥ 1) = 0.79** — nearly an **80% chance** of producing at least one key pass per game. Sphephelo Sithole (λ = 0.43) and Frank Onyeka (λ = 0.29) are significantly lower, and Sangare (λ = 0.17) barely registers creative output. All four players sit below the Man City benchmark (λ = 2.10), but Mokoena's rate suggests genuine attacking intent uncommon for a defensive midfielder at this age level.

---

### Chart 3 — Composite Scatter: BPS vs λ

**Interpretation:**  
The scatter plot reveals Mokoena as a **clear outlier** relative to his AFCON peers, positioned noticeably higher on both axes. The remaining three players cluster in the lower-left quadrant, well below both benchmarks. The bubble size (proportional to composite score) visually reinforces Mokoena's dominance. No player reaches the Man City quadrant (upper-right), but the chart highlights Mokoena as the single strongest prospect relative to the elite benchmark.

---

### Chart 4 — Poisson PMF per Player

**Interpretation:**  
The per-player PMF distributions confirm the probabilistic spread of key-pass events. Mokoena's distribution is the most spread out, reflecting the highest lambda, with meaningful probability mass at k=2 and k=3. The other players' distributions are heavily skewed toward k=0, indicating that **most matches produce no key pass at all**. This reinforces their lower scouting priority.

---

## 6. Player Profiles Summary

### 🟢 Teboho Mokoena — South Africa · Age 23

| Attribute | Value |
|-----------|-------|
| Position | Central Midfielder |
| Matches Played | 7 |
| Pass Accuracy | 78.9% |
| Total Key Passes | 11 |
| BPS P(M3→Shot) | 0.1000 *(0.238× benchmark)* |
| Poisson λ | 1.5714 |
| P(X=0) no KP | 0.2077 |
| P(X≥1) at least 1 KP | **0.7923** |
| Composite Score | **0.4421** |

The **standout prospect** of this analysis. Mokoena combines the highest BPS and highest Poisson rate among all U-26 AFCON midfielders. His 11 key passes across 7 matches, 78.9% pass accuracy and strong composite score make him the **primary scouting recommendation**. Already a South Africa senior international, he offers immediate impact potential.

---

### 🔵 Sphephelo Sithole — South Africa · Age 22

| Attribute | Value |
|-----------|-------|
| Position | Central Midfielder |
| Matches Played | 7 |
| Pass Accuracy | 85.5% |
| Total Key Passes | 3 |
| BPS P(M3→Shot) | 0.0788 *(0.1875× benchmark)* |
| Poisson λ | 0.4286 |
| P(X=0) no KP | 0.6514 |
| P(X≥1) at least 1 KP | 0.3486 |
| Composite Score | 0.1941 |

The youngest player in the cohort at 22. Sithole's **85.5% pass accuracy** is the highest in the group, indicating excellent ball retention, but his creative output remains limited (only 3 key passes). He profiles more as a disciplined possession midfielder than a creator. **Worth monitoring** for development.

---

### 🟡 Frank Onyeka — Nigeria · Age 24

| Attribute | Value |
|-----------|-------|
| Position | Defensive Midfielder |
| Matches Played | 7 |
| Pass Accuracy | 82.7% |
| Total Key Passes | 2 |
| BPS P(M3→Shot) | 0.0491 *(0.117× benchmark)* |
| Poisson λ | 0.2857 |
| P(X=0) no KP | 0.7515 |
| P(X≥1) at least 1 KP | 0.2485 |
| Composite Score | 0.1246 |

A **Brentford FC** player already operating at Premier League level. Onyeka's numbers at AFCON are modest — only 2 key passes and a low BPS — consistent with his defensive role. His club-level experience gives him quality the data alone may understate. Not a primary attacking prospect, but valuable as a **press-resistant ball recycler**.

---

### 🔴 Ibrahim Sangare — Côte d'Ivoire · Age 26

| Attribute | Value |
|-----------|-------|
| Position | Defensive Midfielder |
| Matches Played | 6 |
| Pass Accuracy | 84.0% |
| Total Key Passes | 1 |
| BPS P(M3→Shot) | 0.0273 *(0.0651× benchmark)* |
| Poisson λ | 0.1667 |
| P(X=0) no KP | 0.8465 |
| P(X≥1) at least 1 KP | 0.1535 |
| Composite Score | 0.0708 |

Sangare (**PSV Eindhoven**) is the oldest of the cohort at the upper age boundary. His very low BPS and lambda reflect a deep-lying, shield-the-defence role. Missed one group match, contributing to a slightly lower match tally. His value is positional rather than creative; the stochastic model — which focuses on shot-creation probability — naturally ranks him lowest.

---

## 7. Project Conclusion

This project demonstrates how classical stochastic models — well-established in probability theory — can be applied to real football data to produce **actionable scouting intelligence**.

### Key Findings

1. **Teboho Mokoena** (South Africa, age 23) is the clear standout U-26 midfielder from AFCON 2023. He leads all eligible players on both the Markov-based Ball Progression Score (0.1000) and the Poisson creative rate (λ = 1.57), achieving a composite score of **0.4421** — more than twice that of the second-ranked player. He is the **primary scouting recommendation**.

2. **Sphephelo Sithole** (South Africa, age 22) shows excellent pass accuracy (85.5%) but limited shot-creation at this stage. He is a **medium-term prospect** worth continued monitoring as he develops.

3. **Frank Onyeka** (Nigeria, age 24) operates at Premier League level (Brentford FC) and his AFCON data reflects a disciplined, defensive-midfield role. His real value may exceed what the shot-creation model captures.

4. **Ibrahim Sangare** (Côte d'Ivoire, age 26) sits at the upper age boundary and registers minimal creative output, consistent with a deep-lying shield role.

---

### Limitations & Future Work

- The Markov model assumes **stationarity** of transitions across matches and opponents — in reality, a player's behaviour adapts to the game state.
- The small cohort (4 eligible players) results from a narrow age filter and the curated age-lookup approach. Expanding the lookup would yield more candidates.
- Future iterations could incorporate **physical data** (distance covered, sprint count), defensive actions, or xG-based metrics to build a richer profile.
- A **Hidden Markov Model (HMM)** could capture latent game states (e.g., pressing phase vs. build-up phase), further improving model fidelity.

---

### Methodological Contribution

The combination of **Absorbing Markov Chains** (for ball progression) and **Poisson Processes** (for creative consistency) offers a compact, interpretable two-dimensional scouting fingerprint.

Unlike raw counts, the probabilistic framing accounts for sample-size uncertainty and enables direct benchmarking against elite reference systems. This framework is **generalisable** to any tournament or league where StatsBomb event data is available.

---

*Data source: [StatsBomb Open Data](https://github.com/statsbomb/open-data) · Tournament: AFCON 2023 (Competition ID 1267, Season ID 107)*
