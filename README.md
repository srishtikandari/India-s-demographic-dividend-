# India's Demographic Dividend: A Time-Series Analysis of Population Dynamics (1950–2022)

## Project Overview

India is experiencing one of the largest demographic transitions in the world, characterised by declining fertility, increasing life expectancy, rapid urbanisation, and a growing working-age population. These structural changes have created the potential for a demographic dividend, where favourable age structures can accelerate economic growth if supported by appropriate labour market, education, and health policies.

This project develops a **Demographic Transition Index (DTI)** using **Principal Component Analysis (PCA)** to summarise multiple demographic indicators into a single composite measure. The analysis examines India's demographic transformation over time and evaluates the contribution of key demographic variables to the country's transition.

---

## Project Objectives

This project aims to:

- Examine long-term demographic changes in India.
- Construct a composite Demographic Transition Index using Principal Component Analysis.
- Identify the demographic variables driving India's demographic transition.
- Analyse the evolution of India's demographic transition over time.
- Provide policy insights regarding India's demographic dividend.

---

## Dataset

**Source:** Public demographic dataset containing annual observations for India (1950–2022).

The analysis includes the following demographic indicators:

- Population Density
- Urban Population (%)
- Life Expectancy
- Birth Rate
- Death Rate
- Fertility Rate
- Infant Mortality Rate

---

## Methodology

The project follows a quantitative analytical workflow consisting of:

### Data Preparation

- Data import and cleaning
- Missing value assessment
- Variable standardisation

### Principal Component Analysis (PCA)

Principal Component Analysis was employed to reduce multiple demographic indicators into a single composite index representing India's demographic transition.

The demographic variables were standardised before PCA to ensure comparability across different units of measurement.

### Demographic Transition Index

The first principal component (PC1) was selected as the Demographic Transition Index because it captured the overwhelming majority of variation within the dataset.

The resulting index tracks India's demographic transformation from high fertility and mortality towards lower fertility, improved health outcomes, and increasing urbanisation.

---

## Key Results

### Principal Component Analysis

The first principal component explained approximately **98.4%** of the total variance across the selected demographic indicators.

This exceptionally high proportion indicates that the selected variables collectively describe a common demographic transition process, allowing PC1 to serve as a robust summary measure of India's demographic transformation.

### Variable Contributions

The PCA loadings demonstrate two contrasting demographic regimes.

Variables such as:

- Birth Rate
- Fertility Rate
- Death Rate
- Infant Mortality Rate

were associated with the earlier stages of demographic transition.

Conversely,

- Life Expectancy
- Population Density
- Urban Population

were associated with more advanced stages of demographic development.

### Demographic Transition Index

The Demographic Transition Index illustrates a clear long-run transition in India's demographic structure, reflecting sustained improvements in health, declining fertility, and increasing urbanisation over the study period.

The steady upward trajectory of the index suggests continuous demographic transformation rather than abrupt structural shifts.

---

## Policy Implications

The findings suggest that India's demographic dividend is closely linked to long-term improvements in public health, declining fertility, and increasing urbanisation. However, demographic change alone does not guarantee economic growth.

To fully realise the demographic dividend, policy efforts should prioritise:

- Employment generation for the expanding working-age population.
- Investments in education and skill development.
- Improved labour market participation, particularly among women.
- Strengthening healthcare systems.
- Sustainable urban planning to accommodate continued urbanisation.

These complementary policies are essential for converting favourable demographic conditions into sustained economic development.

---

## Repository Structure

```
India-Demographic-Dividend/
│
├── README.md
├── India_Demographic_Dividend.ipynb
└── images/
```

---

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Results at a Glance

| Component | Result |
|-----------|--------|
| Study Period | 1950–2022 |
| Methodology | PCA |
| Composite Index | Demographic Transition Index |
| Principal Component Retained | PC1 |
| Variance Explained | **98.4%** |

---

## Future Improvements

Future work may extend the analysis by:

- Comparing demographic transitions across Indian states.
- Incorporating labour market and employment indicators.
- Examining the relationship between demographic transition and economic growth.
- Applying clustering techniques to classify demographic regimes.
- Constructing state-level demographic dividend indices.

---

## Author

**Srishti Kandari**

Development Economics | Demography | Regional Development | Data Analytics
