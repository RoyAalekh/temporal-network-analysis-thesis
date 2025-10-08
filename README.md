# Temporal Network Analysis of Global Armed Conflicts

**Master's Thesis in Mathematics with Data Science**  
**Author:** Aalekh Roy  
**Institution:** Institute of Mathematics and Applications, Bhubaneswar, Odisha, India  
**Year:** 2022

## Abstract

This thesis presents an exploratory analysis of global armed conflicts using temporal network methodology over 522 years (1500-2022). The study focuses on methodology development and preliminary pattern identification to establish a framework for temporal conflict analysis.

The work involved substantial data engineering to convert unstructured Wikipedia-derived conflict data into temporal network format suitable for analysis. Starting with raw data from Bajpai and Singh's dataset, 3,555 conflict records were processed and transformed into a temporal multigraph with 3,146 nodes and 29,670 time-stamped edges. Using Gephi software, visualizations were constructed and standard network metrics were applied to identify patterns in conflict evolution and key actors.

## Research Overview

### Objective
To analyze global armed conflict patterns using temporal network analysis, identifying key structural properties and evolutionary dynamics of conflict networks across different historical periods.

### Methodology

**Data Sources:**
- Primary: Wikipedia-derived conflict data
- Coverage: 522 years of global armed conflicts
- Network Structure: 3,146 nodes (countries/entities), 29,670 temporal edges

**Network Construction:**
- **Nodes:** Countries and political entities involved in conflicts
- **Edges:** Temporal relationships representing shared conflict participation
- **Time Resolution:** Yearly intervals
- **Edge Weights:** Frequency of conflict co-participation

**Analytical Framework:**
- Temporal multigraph representation
- Network centrality measures (degree, betweenness, closeness)
- Community detection algorithms
- Temporal evolution analysis
- Statistical network properties

### Key Findings

**Structural Properties:**
- Identification of "hub" nations with high conflict centrality
- Power-law degree distribution characteristics
- High clustering coefficients indicating alliance structures
- Small-world properties in conflict networks

**Temporal Dynamics:**
- Evolution of conflict network density over time
- Shifting patterns of geopolitical alliances
- Identification of conflict propagation pathways
- Historical periods of network reconfiguration

**Methodological Contributions:**
- Application of temporal networks to conflict analysis
- Development of time-interval based edge representation
- Integration of multiple network metrics for exploratory analysis

## Technical Implementation

**Tools and Technologies:**
- **Data Processing:** Python (pandas, numpy) for data cleaning and transformation
- **Network Analysis:** Gephi with Force Atlas 2 layout algorithm
- **Visualization:** Network graphs, static screenshots via Gephi
- **Statistical Analysis:** Network metrics and centrality measures

**Data Engineering:**
- Python-based processing of Wikipedia-derived dataset
- Data cleaning and standardization using pandas/numpy
- Temporal edge list creation for Gephi import
- Time-interval based conflict relationship mapping

## Research Significance

### Academic Contributions
- Exploratory temporal network analysis of 522 years of global conflicts
- Methodological framework development for temporal conflict network analysis
- Demonstration of network science approaches in conflict studies

### Practical Applications
- Understanding conflict escalation patterns
- Identifying key geopolitical actors
- Informing conflict prevention strategies
- Historical pattern recognition for policy analysis

## Files

- `thesis.pdf` - Complete thesis document
- `masters_thesis_abstract.pdf` - Research abstract and summary
- `README.md` - This documentation

## Methodology Details

### Network Construction Process
1. **Data Collection:** Systematic extraction of conflict data from structured sources
2. **Entity Recognition:** Identification and standardization of country/entity names
3. **Temporal Alignment:** Chronological ordering and time-interval assignment
4. **Edge Creation:** Definition of conflict co-participation relationships
5. **Network Validation:** Cross-reference with historical conflict databases

### Statistical Analysis
- **Degree Distribution:** Analysis of node connectivity patterns
- **Centrality Measures:** Identification of influential actors
- **Modularity Analysis:** Community structure detection
- **Temporal Metrics:** Evolution of network properties over time

### Limitations and Future Work
- Data quality dependency on source accuracy
- Binary relationship modeling (future: weighted relationships)
- Annual resolution limitations (future: higher temporal resolution)
- Integration with additional conflict databases for validation

## Academic Context

This research demonstrates proficiency in:
- **Complex Systems Analysis:** Large-scale network modeling and analysis
- **Data Science:** Statistical analysis of behavioral datasets
- **Computational Methods:** Algorithm development and implementation
- **Research Methodology:** Systematic approach to empirical analysis
- **Mathematical Modeling:** Theoretical framework development

## Citation

```
Roy, A. (2022). Temporal Network Analysis of Global Armed Conflicts. 
Master's Thesis, Institute of Mathematics and Applications (IMA), Bhubaneswar, Odisha, India.
Supervisor: Dr. Rishi Ranjan Singh, Department of Computer Science Engineering, IIT Bhilai, India
```

## Technical Skills Demonstrated

- Large-scale data processing and cleaning
- Network science and graph theory applications  
- Time-series analysis and temporal modeling
- Statistical analysis and hypothesis testing
- Data visualization and interpretation
- Python programming and scientific computing
- Research documentation and academic writing

---

*This thesis represents original research conducted as part of Master's degree requirements in Mathematics with Data Science specialization.*