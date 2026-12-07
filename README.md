# Connections Between Marvel Superheroes: A Network Science Project

## Project Overview

This research project examines the structural organization of the Marvel Universe using network science techniques, centrality measures, community detection, and comparative network analysis.

## Research Questions

- Which Marvel characters hold the most structurally important positions within the network?
- Do Marvel characters form distinct communities based on shared comic book appearances?
- How do large crossover events affect character centrality and overall network structure?

## Dataset

[The Marvel Universe Social Network — Kaggle](https://www.kaggle.com/datasets/csanhueza/the-marvel-universe-social-network)

The original bipartite character-comic network was projected into a weighted, undirected character co-appearance network.

## Network Variations

| Version | Method |
|---|---|
| V1 | Baseline — raw co-appearance counts |
| V2 | Fractional edge weighting |
| V3 | Logarithmic edge weighting |
| V4 | Removal of large crossover comics |

## Methodology

- Data cleaning and preprocessing
- Bipartite network projection
- Network construction and validation
- Small-world network analysis
- Character centrality analysis
- Community detection
- Spearman rank correlation
- Crossover sensitivity analysis

## Key Findings

- The baseline giant connected component contained 6,403 characters and 171,589 edges.
- The network exhibited properties consistent with a small-world network relative to a theoretical random network baseline.
- The top 1% of characters accounted for 17.77% of the total network degree.
- Captain America, Spider-Man, and Iron Man consistently occupied the top three weighted degree positions across all four network variations.
- Fifteen of the original top 20 characters remained in the top 20 across all four versions.
- Removing large crossover comics substantially reduced edges and triangles while having relatively little effect on clustering, diameter, and average shortest path length.

## Tools and Technologies

- Python
- Pandas
- NumPy
- NetworkX
- Matplotlib
- Seaborn
- Gephi
- Visual Studio Code
- Jupyter Notebook

## Repository Structure

- `data/` — Original datasets, processed datasets, and Gephi exports
- `notebooks/` — Data preparation and network analysis
- `gephi/` — Network project files
- `results/` — Research findings and visualizations
- `docs/` — Final research paper and presentation

## Limitations

- Comic co-appearances do not necessarily represent direct character interactions.
- The dataset represents a static network without publication dates.
- Small-world analysis relies on theoretical random network estimates.
- Eigenvector centrality weighting and convergence introduce methodological uncertainty.

## Contributors

- Angela Iraya
- Eli Licona Pineda
- Sofia Martinez

## Academic Information

University of North Carolina at Charlotte

School of Data Science

DSBA 6326 — Network Science

Fall 2026
