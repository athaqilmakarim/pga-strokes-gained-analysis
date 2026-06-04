# Visualisation and Analysis of Tiger Woods' Golf Shots

A data visualisation project analysing Tiger Woods' PGA Tour performance using strokes gained statistics (2015–2022). The goal was to identify which shot types — putting, around the green, approach, and off the tee — most influence overall tournament performance.

## Project Overview

Strokes gained is a metric that measures a player's performance relative to the field average. A positive value means the player outperformed the field, while a negative value means they fell behind. By breaking down Tiger's game into four key shot categories, this project explores which areas contributed most to his success.

## Key Findings

- **Approach shots** had the strongest and most consistent positive impact on Tiger's overall scoring
- **Putting** showed the strongest negative correlation with tournament finishing position — meaning better putting led directly to better results
- **Around the Green** was consistently Tiger's weakest category across the dataset
- Simulated improvements showed that gains in approach play produced the biggest boost to total strokes gained

## Visualisations

- **Strokes Gained Distribution** — Boxplot showing variability across all four shot categories
- **Radar Chart** — Overview of Tiger's overall performance profile
- **Performance Trends Over Time** — Moving average line chart tracking each category from 2015–2022
- **Yearly Comparison** — Bar chart comparing average strokes gained by category per year
- **Correlation Heatmap** — Shows relationships between each shot type and tournament finishing position
- **Player Comparison** — Tiger Woods vs Rory McIlroy across all strokes gained categories
- **Round-by-Round Analysis** — Cumulative strokes gained across rounds in a PGA Championship
- **Interactive Simulation** — ipywidgets-based tool allowing real-time adjustment of shot category metrics to model performance outcomes

## Tech Stack

- **Language:** Python
- **Notebook:** Jupyter Notebook
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, ipywidgets

## Data Source

PGA Tour Golf Data (2015–2022) — curated by Stefan Jenss on GitHub, originally sourced from Kaggle. The dataset contains round-level performance data including strokes gained metrics for all PGA Tour players.

## How to Run

1. Clone the repository
   ```
   git clone https://github.com/athaqilmakarim/pga-strokes-gained-analysis.git
   ```

2. Install dependencies
   ```
   pip install pandas matplotlib seaborn ipywidgets jupyter
   ```

3. Launch Jupyter Notebook
   ```
   jupyter notebook pga_strokes_gained_analysis.ipynb
   ```

> Note: ipywidgets is required for the interactive simulation tool. If the sliders don't appear, run `jupyter nbextension enable --py widgetsnbextension` in your terminal.

## Project Structure

```
pga-strokes-gained-analysis/
├── pga_strokes_gained_analysis.ipynb   # Main analysis notebook
├── pga_sg.csv                          # Dataset
├── output/                             # Generated visualisation images
└── README.md
```
