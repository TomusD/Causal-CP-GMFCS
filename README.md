# Causal-CP-GMFCS

Code for the paper "Causal modeling quantifies drivers of gross motor function in a population-based cerebral palsy registry". Causal Bayesian networks (bnlearn) with multiple imputation, bootstrap model averaging and interventional odds ratios on SCPE registry data.

## Overview

This repository contains the analysis code for a causal Bayesian network study of gross motor function (GMFCS) in 1,093 children from the Greek CP registry, a population-based member of the Surveillance of Cerebral Palsy in Europe (SCPE) network. The notebooks are provided as HTML exports with all outputs.

## Contents

| Notebook | Description |
| :--- | :--- |
| `split_and_imputation_10_folds.html` | Stratified 10-fold split (Python) and multiple imputation with random forests (R `mice`), 15 imputed datasets per fold. |
| `dag_causal_baseline_10_folds.html` | Structure learning (tabu search, BIC, structural constraints), bootstrap model averaging, 10-fold evaluation, consensus DAG, and interventional odds ratios with bootstrap CIs and BY-adjusted p-values (R `bnlearn`). |
| `baseline_10_folds.html` | Logistic regression and SVM baselines tuned with Optuna on the same folds and imputations (Python). |

## Data

The registry data are not included in this repository.

## Variables

The analysis uses 29 variables from the SCPE data collection form. The table maps each variable name in the code to its registry field and SCPE form item, grouped by the developmental stages used as structural constraints.

| Variable in code | Registry field | SCPE item | Description |
| :--- | :--- | :--- | :--- |
| **Background** | | | |
| `Gender` | `Gender` | Q10 | Sex |
| `MaternalAgeGroups` | `MotherBirthDate` | Q15 | Maternal age group at birth |
| `PrevPregSuccess` | `PrevPregSuccess` | Q16 | Number of previous pregnancies |
| `YearOfBirth` | `DateOfBirth` | Q3 | Year-of-birth group |
| `SeasonOfBirth` | – | – | Season of birth |
| `AtticaVsProvince` | `PrefectureAndCountry` | Q5/Q6 | Residence in Attica or another region |
| **Pregnancy** | | | |
| `NumbersOfBabies` | `NumbersOfBabies` | Q13 | Singleton or multiple birth |
| `GeneticSyndromes` | `Syndromes` | Q39 | Diagnosed genetic syndrome |
| `BrainMalformation` | `BrainMalformation` | – | Brain malformation |
| `DurationOfPregnancy` | `DurationOfPregnancy` | Q12 | Gestational age group |
| **Delivery** | | | |
| `KindOfChildbirth` | `KindOfChildbirth` | Q17 | Mode of delivery |
| `WeightOfBirth` | `WeightOfBirth` | Q11 | Birth weight group |
| **Neonatal** | | | |
| `HospitalizedInNCU` | `HospitalizedInNCU` | Q50 | NICU admission |
| `CPAP` | `CPAP` | Q51 | Ventilatory support (CPAP) in the NICU |
| `Seizures` | `Seizures` | Q54 | Neonatal seizures (first 72 hours) |
| `PostNeonatalMRIPattern` | `GoverningResultMRIMeta` | Q58 | MRICS pattern (A–E) on post-neonatal MRI |
| `PostNeonatalMRILesionSide` | `HemisphereNeonatesResultMeta` | Q60 | Lesion laterality on post-neonatal MRI |
| **Childhood** | | | |
| `GMFCS` | `GrossMotorFunction` | Q24 | Outcome: GMFCS level, binarized into I/II and III/IV/V |
| `BFMF` | `AmfixiriMotorFunction` | Q22 | Bimanual fine motor function, binarized into I/II and III/IV/V |
| `CPSubtype` | `TypeOfCerebralPalsy`, `BSCPlUSCP` | Q19, Q20 | CP subtype |
| `GradeOfRetardation` | `GradeOflRetardation` | Q27 | Intellectual disability grade, binarized into 0/1 and 2/3/4 |
| `ImpairmentVision` | `ImpairmentVision` | Q30 | Visual impairment |
| `HearingDisability` | `HearingDisability` | Q32 | Hearing impairment |
| `HistoryOfEpilepsy` | `HistoryOfEpilepsy` | Q34 | History of epilepsy |
| `PostNeonatalCP` | `After27Days` | Q46 | CP acquired after the neonatal period |
| `CPDiagnosisAgeGroups` | Derived from recorded dates | – | Age group at CP diagnosis |
| `ChronologicalAgeOfLastMRI_ord` | `ChronologicalAgeOfLastMRI` | Q57 | Age group at last MRI |
| **Not assigned to a stage** | | | |
| `ImagingTests` | `ImagingTests` | Q55 | Number of imaging examinations |
| `CenterName` | `CenterName` | Q1 | Reporting center |
