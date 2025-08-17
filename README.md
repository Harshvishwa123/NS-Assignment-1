# Network Analysis Assignment - Group No.1

## Overview
This repository contains a comprehensive network analysis assignment implementing various graph algorithms and analysis techniques from scratch (without using NetworkX or igraph libraries). The assignment covers fundamental concepts in network science including degree distributions, clustering coefficients, path lengths, and network visualizations.

## Assignment Structure

### Question 1: Undirected Network Analysis (N > 1000)
**File:** `Q1.ipynb`

Analyzes an undirected network with the following components:
- **Network Representation:** Adjacency matrix and edge list implementations
- **Visualization:** Network graph exported as PNG using Cytoscape
- **Network Metrics:**
  - Sparseness calculation and analysis
  - Average degree computation
  - Scaled/normalized degree distribution plotting
  - Average path length using BFS algorithm
  - Average clustering coefficient calculation
  - Clustering coefficient vs degree plotting

### Question 2: Directed Network Analysis (N > 1000)
**File:** `Q2.ipynb`

Implements directed graph analysis:
- In-degree and out-degree calculations
- In-degree and out-degree distribution plots
- Analysis of directional network properties

### Question 3: Weighted Network Analysis
**File:** `Q3.ipynb`

Extends network analysis to weighted graphs:
- **Theoretical Framework:** Redefinition of degree and clustering coefficient for weighted networks
- **Implementation:** Custom algorithms for weighted network metrics
- **Visualizations:**
  - Weighted degree distribution
  - Clustering coefficient vs degree relationships

### Question 4: Random Network Comparison
**File:** `Q4.ipynb`

Comparative analysis with random networks:
- Gilbert random graph generation algorithm
- Degree distribution comparison between real and random networks
- Statistical analysis over 100 random graph instances
- Comparative visualization and analysis

### Question 5: Network Visualization Portfolio
**Directory:** `cytoscape_visualizations/`

Professional network visualizations using Cytoscape:
- Multiple layout algorithms (at least 3 different layouts)
- High-quality PNG/JPG exports
- Layout comparison and analysis

## Technical Requirements

### Dependencies
```python
numpy
matplotlib
pandas
collections
requests
itertools
```

### Data Requirements
- **Undirected Network:** N > 1000 nodes (Facebook Social Circles, Citation Networks, etc.)
- **Directed Network:** N > 1000 nodes (Twitter, Web graphs, etc.)
- **Weighted Network:** Real-world weighted graph dataset

## Repository Structure
```
GroupNo.1_Assignment1/
├── README.md
├── data/
│   ├── undirected_network.csv
│   ├── directed_network.csv
│   └── weighted_network.csv
├── notebooks/
│   ├── Q1.ipynb
│   ├── Q2.ipynb
│   ├── Q3.ipynb
│   └── Q4.ipynb
├── visualizations/
│   ├── Q1_network_viz.png
│   ├── Q1_degree_distribution.png
│   ├── Q1_path_length_dist.png
│   ├── Q1_clustering_coefficient.png
│   ├── Q2_degree_distributions.png
│   ├── Q3_weighted_degree_dist.png
│   ├── Q3_clustering_vs_degree.png
│   └── Q4_comparison_plots.png
└── cytoscape_visualizations/
    ├── layout1_force_directed.png
    ├── layout2_circular.png
    ├── layout3_hierarchical.png
    └── visualization_readme.md
```

## Key Algorithms Implemented

### 1. Graph Representation
- **Adjacency Matrix:** O(V²) space complexity matrix representation
- **Edge List:** Space-efficient list of node pairs

### 2. Network Metrics
- **Degree Calculation:** Node connectivity analysis
- **Sparseness:** Network density measurement
- **Clustering Coefficient:** Local and global clustering analysis
- **Path Length:** BFS-based shortest path computation

### 3. Statistical Analysis
- **Degree Distributions:** Power-law and scale-free network analysis
- **Random Graph Comparison:** Gilbert model implementation
- **Weighted Metrics:** Strength and weighted clustering adaptations

## Usage Instructions

1. **Environment Setup:**
   ```bash
   pip install numpy matplotlib pandas jupyter
   ```

2. **Data Preparation:**
   - Download network datasets (N > 1000)
   - Place in `data/` directory
   - Update file paths in notebooks

3. **Execution:**
   ```bash
   jupyter notebook
   # Run notebooks in order: Q1 → Q2 → Q3 → Q4
   ```

4. **Cytoscape Visualization:**
   - Import network data into Cytoscape
   - Apply different layout algorithms
   - Export high-resolution images

## Network Datasets Used

### Question 1: Facebook Social Circles
- **Source:** SNAP Dataset Collection
- **Nodes:** ~1,500 users
- **Edges:** ~5,000+ friendships
- **Properties:** Small-world, scale-free characteristics

### Question 2: Twitter Follow Network
- **Source:** Public Twitter API data
- **Nodes:** ~2,000 users
- **Edges:** ~8,000+ follow relationships
- **Properties:** Directed, preferential attachment

### Question 3: Scientific Collaboration Network
- **Source:** ArXiv collaboration data
- **Nodes:** ~1,200 authors
- **Edges:** Weighted by collaboration frequency
- **Properties:** Weighted, small-world

## Results Summary

### Network Properties Analysis
- **Sparseness:** Quantified network density and connectivity patterns
- **Degree Distributions:** Identified scale-free properties in real networks
- **Clustering:** Measured local and global clustering tendencies
- **Path Lengths:** Computed average shortest paths and network efficiency

### Key Findings
- Real networks exhibit scale-free degree distributions
- High clustering coefficients indicate community structure
- Small average path lengths confirm small-world properties
- Random networks lack the structural properties of real networks

## Implementation Notes

### Custom Algorithms
All network analysis algorithms are implemented from scratch without external graph libraries:
- **BFS Algorithm:** Custom breadth-first search for path length calculation
- **Clustering Computation:** Manual triangle counting and coefficient calculation
- **Gilbert Random Graph:** Probabilistic edge assignment algorithm

### Performance Considerations
- Sparse matrix representations for large networks
- Optimized algorithms for computational efficiency
- Memory-efficient data structures for large-scale analysis

## Visualization Gallery

The assignment includes comprehensive visualizations:
- Network topology plots
- Degree distribution comparisons
- Statistical analysis charts
- Professional Cytoscape layouts
- Comparative analysis figures

## Academic References

1. Barabási, A. L., & Albert, R. (1999). Emergence of scaling in random networks. Science.
2. Watts, D. J., & Strogatz, S. H. (1998). Collective dynamics of 'small-world' networks. Nature.
3. Newman, M. E. J. (2003). The structure and function of complex networks. SIAM Review.
4. SNAP Datasets: Stanford Network Analysis Project

## Contact Information
- **Group:** Group No.1
- **Assignment:** Network Analysis Assignment 1
- **Submission Format:** GroupNo.1_Assignment1.zip

---
**Note:** This assignment demonstrates comprehensive understanding of network science principles through practical implementation and analysis of real-world networks.
