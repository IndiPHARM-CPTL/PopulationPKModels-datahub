# **Metformin – Goswami et al. (2014)**

**Drug class:** Biguanide

**Model type:** PopPK model (PGx)

**Patient population:** Healthy volunteers (n = 102) and patients with type 2 diabetes (n = 133)

**Model implementation:** R (mrgsolve), NONMEM

**Reconstruction status:** Not all covariate coefficients were available.

## **Original Publication**

```
Goswami S, Yee SW, Stocker S, Mosley JD, Kubo M, Castro R, Mefford JA, Wen C, Liang X, Witte J, Brett C, Maeda S, Simpson MD, Hedderson MM, Davis RL, Roden DM, Giacomini KM, Savic RM. Genetic variants in transcription factors are associated with the pharmacokinetics and pharmacodynamics of metformin. Clin Pharmacol Ther. 2014;96(3):370–379. DOI: [10.1038/clpt.2014.109](https://doi.org/10.1038/clpt.2014.109)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026).
*PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software].
[GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Characteristics | Value |
|---|---:|
| Total study population | 546 |
| Population PK analysis | 235 |
| Healthy volunteers | 102 |
| Patients with type 2 diabetes | 133 |
| Plasma PK observations | 2382 |
| Patients included in HbA1c analysis | 440 |

### **Baseline Characteristics**

| Characteristics | T2DM: Kaiser Southeast | Healthy: 6112/6113 | Healthy: 865/767 |
|---|---:|---:|---:|
| Sample size | 133 | 57 | 45 |
| Male | 44 | 21 | 23 |
| Female | 89 | 36 | 22 |
| European American (%) | 18 | 32 | 84 |
| African American (%) | 76 | 58 | 11 |
| Asian American (%) | 4 | 10 | 5 |
| Other (%) | 2 | — | — |
| Age (years), median (range) | 58 (33–79) | 25 (18–45) | 31 (18–44) |
| Body weight (kg), median (range) | 98 (58–182) | 73 (49–136) | 70 (44–112) |
| Baseline HbA1c (%), median (range) | 7.7 (5.2–11.9) | — | — |
| Daily metformin dose (mg), median (range) | 1000 (250–2500) | — | — |

## **Structural Model**

- Two-compartment model with first-order absorption and elimination.
- Delayed absorption (one transit compartment).

## **Note**
- The original artical provided the structural PK parameters and covariate, but a table of finalized PK estimates with covariate coefficients could not be identified.


By Merilyn Xie, on 12/7/2026
