# Temporal Network Analysis of Global Armed Conflicts

**Master's Thesis in Mathematics with Data Science**  
**Author:** Aalekh Roy  
**Institution:** Dr. B.R. Ambedkar University Delhi (AUD)  
**Year:** 2022  

## Abstract

This thesis presents a comprehensive temporal network analysis of global armed conflicts spanning 522 years (1500-2022). Using network science methodologies, this research models conflicts as temporal networks to understand patterns of conflict propagation, alliance structures, and geopolitical dynamics over time.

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
- Novel application of temporal networks to conflict analysis
- Development of time-interval based edge representation
- Integration of multiple network metrics for comprehensive analysis

## Technical Implementation

**Tools and Technologies:**
- **Network Analysis:** Gephi, NetworkX
- **Data Processing:** Python, Pandas
- **Visualization:** Network graphs, temporal heatmaps
- **Statistical Analysis:** R, network statistics

**Data Engineering:**
- Web scraping and data extraction from Wikipedia
- Temporal data cleaning and standardization
- Network construction algorithms
- Validation against historical records

## Research Significance

### Academic Contributions
- First comprehensive temporal network analysis of 500+ years of global conflicts
- Methodological framework for temporal conflict network analysis
- Empirical validation of network science approaches in conflict studies

### Practical Applications
- Understanding conflict escalation patterns
- Identifying key geopolitical actors
- Informing conflict prevention strategies
- Historical pattern recognition for policy analysis

## Files

- `thesis.pdf` - Complete thesis document
- `abstract.pdf` - Research abstract and summary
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
Master's Thesis, Dr. B.R. Ambedkar University Delhi.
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