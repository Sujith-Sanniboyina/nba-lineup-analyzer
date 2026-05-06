# NBA Lineup Synergy Analyzer

> A machine learning system that predicts the effectiveness of any 5-player NBA lineup by modeling role compatibility and lineup balance.

## Problem

NBA teams test hundreds of lineups per season. Traditional evaluation metrics are noisy. Our model predicts lineup success before a single possession is played.

## Approach

We built a **regularized regression model** that learns from historical lineup data, capturing:
- **Role archetypes** (ball-dominant guards, 3&D wings, stretch bigs, etc.)
- **Pairwise synergies** (e.g., two ball-dominant guards typically hurt each other)
- **Positional balance** (spacing, defense, playmaking)

## Data

- 5 seasons (2020-2025) of NBA play-by-play data
- 50,000+ unique lineup stints
- Source: `nba_api` Python wrapper

## Architecture
```
User selects 5 players → Role mapping → Feature extraction → Ridge regression → Prediction + Explanation
```

## Quick Start

```bash
git clone https://github.com/Sujith-Sanniboyina/nba-lineup-analyzer
cd nba-lineup-analyzer
pip install -r requirements.txt
streamlit run src/app/streamlit_app.py
```
## Results
Cross-validated R²: 0.62 on held-out lineup stints

Outperforms simple plus/minus baseline by 34%

## Example Output
Lineup: Luka Doncic, Kyrie Irving, Derrick Jones Jr., P.J. Washington, Daniel Gafford

Predicted Net Rating: +4.2 pts/100 possessions

Explanation:

Two ball-dominant guards (Doncic, Irving) - will one play off-ball?

Derrick Jones Jr. provides 3&D wing value

No stretch big - spacing may be compromised

Suggestion: Replace Daniel Gafford with Maxi Kleber for better floor spacing (+2.1 predicted improvement)

## Tech Stack
Python, pandas, scikit-learn (Ridge regression)

nba_api for data extraction

Streamlit for interactive UI

## Team
Sujith Sanniboyina
Andrew Permatigari

## License
MIT
