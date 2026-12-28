# Ames-Mutagenicity-Deep-Learning
Computational Ames mutagenicity prediction using molecular fingerprints, graph neural networks, SMILES-based transformers, and 3D structure-aware transformers. Published in ACS Omega (2026).

# Ames Mutagenicity Benchmark with Molecular Representations and Deep Learning

[![Publication](https://img.shields.io/badge/Journal-ACS%20Omega-blue)](https://doi.org/10.1021/acsomega.6c10434)
[![DOI](https://img.shields.io/badge/DOI-10.1021%2Facsomega.6c10434-green)](https://doi.org/10.1021/acsomega.6c10434)

## About the Research

This repository presents the published research on computational Ames mutagenicity prediction using multiple molecular representations, including molecular fingerprints, molecular graphs, SMILES-based transformers, and three-dimensional (3D) structure-aware transformers.

The research evaluates these modeling approaches using a harmonized dataset and a common repeated scaffold-balanced evaluation protocol to investigate predictive performance, model generalizability, and domain-specific reliability for computational toxicity screening and chemical safety assessment.

## Research Highlights

- Harmonization of five publicly available Ames mutagenicity datasets, yielding 11,805 unique compounds.
- Evaluation of molecular fingerprints, Chemprop, ChemBERTa, and Uni-Mol pipelines under 25 repeated scaffold-balanced 80/10/10 splits.
- Best-performing individual pipeline: fine-tuned Uni-Mol v2 (ROC-AUC: 87.57 ± 2.25%).
- Cross-representation ensemble achieving a ROC-AUC of 87.82 ± 1.43% and an accuracy of 80.49 ± 1.78%.
- Evaluation of parameter-efficient fine-tuning using weight-decomposed low-rank adaptation (DoRA), updating less than 2.2% of encoder parameters.
- Assessment of model reliability across molecular weight, lipophilicity, and structural alert categories.

## Methodology

**Public Datasets → Data Harmonization → Molecular Representations → Scaffold-Balanced Splitting → Machine Learning and Deep Learning → Ensemble Learning → Ames Mutagenicity Prediction → Applicability Domain and Error Analysis**

## Publication

**Title:** From Fingerprints to 3D Structure-Aware Transformers: Evaluating Ames Mutagenicity Modeling Pipelines under Repeated Scaffold-Balanced Evaluation

**Authors:** Sargol Mazraedoost and Yeonjoon Kim

**Journal:** ACS Omega (2026)

**DOI:** https://doi.org/10.1021/acsomega.6c10434

## Code and Data Availability

As described in the published article's Data Availability Statement, the project repository archives harmonized compound identifiers (canonical SMILES, standard InChI, and InChIKeys), all 25 scaffold split partition memberships, training configurations, and scripts. The modeling pipelines use third-party implementations and pretrained weights available from their original distributors.

**Repository:** https://github.com/SargolMazraedoost/tox-ames-bench

## Citation

If you use or discuss this research, please cite the original peer-reviewed article:

Mazraedoost, S., & Kim, Y. (2026). From fingerprints to 3D structure-aware transformers: Evaluating Ames mutagenicity modeling pipelines under repeated scaffold-balanced evaluation. *ACS Omega*. https://doi.org/10.1021/acsomega.6c10434

## Keywords

`Ames Mutagenicity` · `Computational Toxicology` · `Chemical Safety` · `Quantitative Structure–Activity Relationship (QSAR)` · `Cheminformatics` · `Molecular Representation Learning` · `Molecular Fingerprints` · `Graph Neural Networks (GNNs)` · `Directed Message Passing Neural Networks (D-MPNNs)` · `Chemprop` · `ChemBERTa` · `SMILES` · `Uni-Mol` · `3D Structure-Aware Transformers` · `Machine Learning (ML)` · `Deep Learning (DL)` · `Ensemble Learning` · `Parameter-Efficient Fine-Tuning (PEFT)` · `Weight-Decomposed Low-Rank Adaptation (DoRA)` · `Scaffold-Balanced Evaluation` · `Applicability Domain` · `Structural Alerts` · `Molecular Property Prediction`

**Researcher:** Sargol Mazraedoost

**Full article:** https://doi.org/10.1021/acsomega.6c10434
