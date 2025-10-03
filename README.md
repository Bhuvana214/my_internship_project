# my_internship_project
Predictive Modelling of Drug-Drug Interactions in Rheumatoid Arthritis Personalised Medicine Using Network Pharmacology and Machine Learning: An Integrated Systems Biology Approach
# Predictive Modeling of Drug–Drug Interactions in Personalized Medicine Using Network Pharmacology in Rheumatoid Arthritis (RA)

## Overview

This project integrates network pharmacology and machine learning to predict drug–drug interactions (DDIs) in rheumatoid arthritis (RA) treatment, enabling personalized medicine approaches. By analyzing 212 RA drugs and their molecular interactions, we develop predictive models that can assess DDI risks based on patient-specific factors.

## Objectives

### 1. Comprehensive Data Integration and Network Construction
- Systematically collect multi-source biological data including drug-target interactions, disease-gene associations, and molecular pathways
- Integrate data from established databases (DrugBank, PubChem, GeneCards, DisGeNET, DGIdb)
- Construct comprehensive drug-target-disease interaction networks using Cytoscape and NetworkX

### 2. Predictive Model Development
- Develop robust machine learning models (Random Forest, XGBoost, GNN, AMF) for DDI prediction
- Leverage network topology and molecular features to enhance prediction accuracy
- Identify novel therapeutic opportunities through computational analysis

### 3. Personalized Medicine Integration
- Incorporate genomic data and electronic health records (EHR) for personalized predictions
- Develop individualized risk profiles for DDIs based on patient-specific genetic and clinical factors

### 4. Clinical Decision Support
- Generate comprehensive reports with clear clinical interpretations
- Provide actionable insights for drug development, clinical practice, and regulatory decision-making

## Workflow

### 1. Data Collection
**Input:** 212 RA drugs with SMILES notation
- Drug Database: Drugs collected from PubChem and DrugBank
- SMILES Data: Chemical structure representations for computational analysis

### 2. ADMET Prediction (SwissADME)
**Tools:** SwissADME server

**Extracted Descriptors:**
- Lipinski violations
- Veber violations
- Solubility metrics (ESOL, Ali, SILICOS-IT)
- Blood-Brain Barrier (BBB) permeability
- Gastrointestinal (GI) absorption
- PAINS alerts

### 3. Drug–Gene Interaction Analysis (Cytoscape)
**Input:** Drug–gene interaction data from DGIdb

**Analysis Steps:**
- Identify top 10 hub genes targeted by multiple RA drugs
- Distinguish unique vs. shared drug targets
- Link genes to biological pathways (KEGG, Reactome)

**Output:** Key RA genes and immune/inflammatory pathways affected by drugs

### 4. Drug–Drug Interaction Network Analysis (Cytoscape)
**Input:** DDI data from STITCH database (100 RA drugs)

**Analysis Steps:**
- Construct DDI network in Cytoscape
- Use CytoHubba to identify hub drugs (degree centrality, betweenness, clustering)
- Select top 30 hub drugs with highest interaction degrees
- Build focused DDI sub-network

**Output:** Visualized DDI hub network highlighting key interacting RA drugs

### 5. Machine Learning Pipeline

**Data Preparation:**
- Data loading and preprocessing
- Feature and target selection
- Target encoding (categorical to numeric)
- Train-test split

**Model Development:**
- Hyperparameter Optimization: GridSearchCV with Random Forest
- Feature Importance Analysis: Identify key ADMET predictors
- Dimensionality Reduction: PCA for visualization (2 principal components)

**Personalized Medicine Integration:**
- Linear Regression: Baseline for individual DDI risk scoring
- Random Forest: Capture complex interactions between ADMET properties, network features, and patient variables
- Visual Analytics: PCA plots and ROC curves for risk stratification

## Technologies & Tools

- **Programming:** Python 3.8+
- **Data Sources:** DrugBank, PubChem, DGIdb, STITCH, GeneCards, DisGeNET
- **Network Analysis:** Cytoscape, CytoHubba, NetworkX
- **ADMET Prediction:** SwissADME
- **Machine Learning:** scikit-learn, XGBoost
- **Visualization:** Matplotlib, Seaborn
- **Pathway Analysis:** KEGG, Reactome

## Key Features

- Comprehensive Drug Database: 212 RA drugs with complete SMILES notation
- Multi-layer Network Analysis: Drug-gene and drug-drug interaction networks
- ADMET-driven Predictions: Pharmacokinetic and safety profile integration
- Hub Drug Identification: Focus on most clinically relevant drug interactions
- Personalized Risk Scoring: Patient-specific DDI risk assessment
- Clinical Decision Support: Actionable insights for precision medicine

## Project Structure

```
├── data/
│   ├── raw/                    # Original drug data and SMILES
│   ├── processed/              # Cleaned and transformed datasets
│   └── networks/               # Cytoscape network files
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_admet_analysis.ipynb
│   ├── 03_network_construction.ipynb
│   ├── 04_ddi_analysis.ipynb
│   └── 05_ml_modeling.ipynb
├── src/
│   ├── data_preprocessing.py
│   ├── network_analysis.py
│   ├── feature_engineering.py
│   └── modeling.py
├── results/
│   ├── figures/
│   ├── models/
│   └── reports/
└── README.md
```

## Results & Outputs

- Network Visualizations: Drug-gene and drug-drug interaction maps
- Hub Drug Rankings: Top 30 most interactive RA drugs
- Predictive Models: Trained ML models for DDI risk assessment
- Feature Importance: Key ADMET properties driving predictions
- PCA Visualizations: Drug clustering and risk stratification
- Clinical Reports: Personalized DDI risk profiles

## Acknowledgments

- Drug data from DrugBank and PubChem
- Interaction data from DGIdb and STITCH
- ADMET predictions powered by SwissADME
- Network analysis tools from Cytoscape

---

**Note:** This is a research project for educational and scientific purposes. Clinical decisions should always be made in consultation with qualified healthcare professionals.
