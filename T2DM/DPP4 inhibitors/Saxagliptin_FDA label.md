
# **Saxagliptin and 5-Hydroxysaxagliptin – Bristol-Myers Squibb (2008), FDA (2009)**

**Drug class:** Dipeptidyl peptidase-4 (DPP-4) inhibitor

**Model type:** Parent–metabolite population pharmacokinetic (PopPK) model

**Patient population:** Healthy volunteers and patients with type 2 diabetes mellitus (T2DM; n = 414)

**Parent drug:** Saxagliptin (BMS-477118)

**Active metabolite:** 5-Hydroxysaxagliptin (BMS-510849)

**Model implementation:** R (mrgsolve), NONMEM

**Reconstruction status:** Provisional reconstruction based on publicly available regulatory documentation

## **Original Reference**

Bristol-Myers Squibb Research and Development.

Saxagliptin and BMS-510849 Population Pharmacokinetic Analyses in Healthy Subjects and Subjects with Type 2 Diabetes Mellitus and Exposure-Response Analyses for Efficacy and Safety in Subjects with Type 2 Diabetes Mellitus.

2008. Document Control No. 930027419.

### **Regulatory Reference**

U.S. Food and Drug Administration (FDA).

Onglyza (saxagliptin). Clinical Pharmacology and Biopharmaceutics Review. NDA 022350. 2009.

Pharmacometric Review, Section 2.2, Tables 11 and 12, pp. 178–185.

[FDA Clinical Pharmacology Review – Part 2](https://www.accessdata.fda.gov/drugsatfda_docs/nda/2009/022350s000_ClinPharmR_P2.pdf)

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original model reference and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026).
*PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software].

[GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)

## **Study Population**

| Baseline Characteristics | Value |
|---|---|
| Study population | Healthy volunteers and patients with T2DM |
| Sample size | 414 |
| Number of clinical pharmacology studies | 4 |
| Number of Phase 3 studies | 1 |
| White subjects | 309 (74.6%) |
| Non-White subjects | 105 (25.4%) |
| Reference body weight (kg) | 84 |
| Reference body surface area (m²) | 1.9 |
| Reference creatinine clearance (mL/min) | 84 |

## **Structural Model**

- Two-compartment model for saxagliptin with first-order absorption and elimination.
- Two-compartment model for the active metabolite, BMS-510849, with first-order distribution and elimination.
- First-order formation of BMS-510849 from saxagliptin.
- Fixed metabolite formation fraction of 0.358.
- Lognormal interindividual variability.
- Correlated random effects between apparent clearance and central volume for both parent and metabolite.
- Study-specific residual error models.

The original metabolite model was developed sequentially, conditional on individual parent PK parameter estimates.

```mermaid
flowchart TD
    A["Absorption compartment"] -->|Ka| B["Saxagliptin central"]
    B <-->|Q| C["Saxagliptin peripheral"]
    B -->|"Fm × CL"| D["BMS-510849 central"]
    D <-->|QM| E["BMS-510849 peripheral"]
    B -->|Other elimination| F["Parent elimination"]
    D -->|CLM| G["Metabolite elimination"]
```

## **Model Equations**

### **Parent Drug: Saxagliptin**

Absorption compartment:

```math
\frac{dA_{GUT}}{dt}=-K_aA_{GUT}
```

Central compartment:

```math
\frac{dA_{CENT}}{dt}
=
K_aA_{GUT}
-
\frac{CL}{V_2}A_{CENT}
-
\frac{Q}{V_2}A_{CENT}
+
\frac{Q}{V_3}A_{PERI}
```

Peripheral compartment:

```math
\frac{dA_{PERI}}{dt}
=
\frac{Q}{V_2}A_{CENT}
-
\frac{Q}{V_3}A_{PERI}
```

### **Metabolite: BMS-510849**

Metabolite formation rate:

```math
R_M=
F_M
\times
\frac{CL}{V_2}A_{CENT}
\times
\frac{MW_M}{MW_P}
```

Central metabolite compartment:

```math
\frac{dA_{MCENT}}{dt}
=
R_M
-
\frac{CL_M}{V_{2M}}A_{MCENT}
-
\frac{Q_M}{V_{2M}}A_{MCENT}
+
\frac{Q_M}{V_{3M}}A_{MPERI}
```

Peripheral metabolite compartment:

```math
\frac{dA_{MPERI}}{dt}
=
\frac{Q_M}{V_{2M}}A_{MCENT}
-
\frac{Q_M}{V_{3M}}A_{MPERI}
```

### **Plasma Concentrations**

Saxagliptin:

```math
C_P=\frac{1000A_{CENT}}{V_2}
```

BMS-510849:

```math
C_M=\frac{1000A_{MCENT}}{V_{2M}}
```

Compartment amounts are expressed in mg, time in hours, and plasma concentrations in ng/mL.

## **Parent–Metabolite Conversion**

| Compound | Molecular Weight (g/mol) |
|---|---:|
| Saxagliptin (anhydrous) | 315.41 |
| BMS-510849 | 331.41 |

```math
MWR=\frac{331.41}{315.41}\approx1.0507
```

The fraction of the administered saxagliptin dose assigned to metabolite formation was fixed at:

```math
F_M=0.358
```

A molecular-weight correction is included in this reconstruction by interpreting the reported formation fraction on a molar basis.

The original sponsor's exact mass-versus-molar scaling convention could not be independently confirmed. MWR can be set to 1 if the original model is subsequently confirmed to use direct mass-based scaling.

## **Population PK Parameters**

### **Saxagliptin**

Parameter estimates were obtained from Table 11 of the FDA pharmacometric review.

| Parameter | Description | Estimate | Unit | RSE (%) | 95% CI |
|---|---|---:|---|---:|---|
| KA | Absorption rate constant | 0.776 | h⁻¹ | 12.8 | 0.582–0.970 |
| CL/F | Apparent clearance | 45.3 | L/h | 2.06 | 43.5–47.1 |
| V2/F | Apparent central volume | 151 | L | 2.11 | 145–157 |
| V3/F | Apparent peripheral volume | 53.8 | L | 26.4 | 26.0–81.6 |
| Q/F | Apparent intercompartmental clearance | 5.74 | L/h | 7.06 | 4.95–6.53 |
| TH_BSA_V2 | BSA effect on V2/F | 0.448 | — | 12.0 | 0.342–0.554 |
| TH_CRCL_CL | Creatinine clearance effect on CL/F | 1.23 | — | 11.5 | 0.952–1.51 |
| TH_FED_KA | Food effect on KA | -0.995 | — | 15.9 | -1.30 to -0.685 |

### **BMS-510849**

Parameter estimates were obtained from Table 12 of the FDA pharmacometric review.

| Parameter | Description | Estimate | Unit | RSE (%) | 95% CI |
|---|---|---:|---|---:|---|
| CLM/F | Apparent metabolite clearance | 7.89 | L/h | 2.31 | 7.53–8.25 |
| QM/F | Apparent metabolite intercompartmental clearance | 1.02 | L/h | 8.67 | 0.847–1.19 |
| V2M/F | Apparent central metabolite volume | 4.23 | L | 7.26 | 3.63–4.83 |
| V3M/F | Apparent peripheral metabolite volume | 5.11 | L | 3.13 | 4.80–5.42 |
| TH_CRCL_CLM | Creatinine clearance effect on CLM/F | 0.444 | — | 15.2 | 0.311–0.577 |
| TH_WT_CLM | Body weight effect on CLM/F | 0.656 | — | 20.3 | 0.395–0.917 |
| TH_RACE_CLM | Race effect on CLM/F | -0.304 | — | 16.9 | -0.405 to -0.203 |
| TH_WT_V2M | Body weight effect on V2M/F | 0.719 | — | 21.3 | 0.419–1.02 |
| FM | Metabolite formation fraction | 0.358 | — | Fixed | — |

## **Covariates**

| Covariate | Associated PK Parameter | Relationship Used in Reconstruction |
|---|---|---|
| Creatinine clearance | CL/F | Power |
| Body surface area | V2/F | Power |
| Food | KA | Exponential categorical |
| Creatinine clearance | CLM/F | Power |
| Body weight | CLM/F | Power |
| Body weight | V2M/F | Power |
| Race | CLM/F | Exponential categorical |

The covariate coefficients were reported in the FDA review. However, the original sponsor appendices containing the exact functional forms were not available in the retrieved documentation.

The relationships below are reconstructed using the reported coefficients and reference values, with support from the covariate effect plots in Figures 5–8.

### **Saxagliptin**

Individual clearance:

```math
(CL/F)_i=
45.3
\left(\frac{CRCL_{P,i}}{84}\right)^{1.23}
e^{\eta_{CL,i}}
```

Individual central volume of distribution:

```math
(V_2/F)_i=
151
\left(\frac{BSA_i}{1.9}\right)^{0.448}
e^{\eta_{V2,i}}
```

Individual absorption rate constant:

```math
K_{a,i}
=
0.776
e^{-0.995FED_i}
e^{\eta_{KA,i}}
```

Food covariate:

- FED = 0: reference condition (fasting).
- FED = 1: fed condition where the original food effect is applicable.

```math
\frac{K_{a,fed}}{K_{a,fasted}}
=
e^{-0.995}
\approx0.370
```

The reconstructed food effect therefore corresponds to an approximately 63% reduction in KA.

The food effect reported in the original model was associated with capsule or oral solution administration. Its applicability to other formulations should be assessed separately.

### **BMS-510849**

Individual metabolite clearance:

```math
(CL_M/F)_i=
7.89
\left(\frac{CRCL_{M,i}}{84}\right)^{0.444}
\left(\frac{WT_i}{84}\right)^{0.656}
e^{-0.304RACE_i}
e^{\eta_{CLM,i}}
```

Individual central metabolite volume:

```math
(V_{2M}/F)_i
=
4.23
\left(\frac{WT_i}{84}\right)^{0.719}
e^{\eta_{V2M,i}}
```

Historical race covariate coding:

- RACE = 0: White (reference group).
- RACE = 1: Non-White (combined group).

```math
\frac{CL_{M,non-White}}{CL_{M,White}}
=
e^{-0.304}
\approx0.738
```

The race covariate is retained for reproduction of the historical model and should not be interpreted as a causal biological relationship or used independently for clinical dosing recommendations.

### **Reference Covariate Values**

| Covariate | Reference | Unit |
|---|---:|---|
| REF_BSA | 1.9 | m² |
| REF_WT | 84 | kg |
| REF_CRCL | 84 | mL/min |
| FED | 0 | — |
| RACE | 0 | — |

Separate creatinine clearance inputs are retained for the parent and metabolite because the original parameter tables distinguish CRCL2 from CRCL. Both are set to 84 mL/min for reference simulations.

## **Body Surface Area (BSA)**

If measured BSA is not available, the Mosteller equation may be used to derive BSA:

```math
BSA=
\sqrt{\frac{HT_{cm}\times WT_{kg}}{3600}}
```

The Mosteller equation is an optional preprocessing method in this reconstruction; its use in the original model has not been confirmed.

## **Interindividual Variability (IIV)**

Interindividual variability was described using exponential random effects.

```math
P_i=P_{TV,i}e^{\eta_i}
```

The values presented in Tables 11 and 12 are already variances, with standard deviations in parentheses.

### **Saxagliptin**

| Parameter | Variance (ω²) | ETA SD | RSE (%) |
|---|---:|---:|---:|
| KA | 0.635 | 0.797 | 12.3 |
| CL/F | 0.0732 | 0.271 | 22.4 |
| V2/F | 0.0597 | 0.244 | 16.5 |

### **BMS-510849**

| Parameter | Variance (ω²) | ETA SD | RSE (%) |
|---|---:|---:|---:|
| CLM/F | 0.156 | 0.395 | 11.1 |
| V2M/F | 0.218 | 0.467 | 16.4 |

No additional IIV estimates were reported for the remaining structural PK parameters.

### **Covariance Between Clearance and Central Volume**

| Random Effects | Reported Covariance | Reported Correlation | RSE (%) |
|---|---:|---:|---:|
| ETA_CL and ETA_V2 | 0.0565 | 0.855 | 20.4 |
| ETA_CLM and ETA_V2M | 0.0824 | 0.447 | 21.5 |

The off-diagonal values are reported covariances and can be directly implemented in the OMEGA matrix.

### **Variance-Covariance Matrix**

Parameter order: KA, CL/F, V2/F, CLM/F, V2M/F.

```math
\Omega=
\begin{bmatrix}
0.635 & 0 & 0 & 0 & 0\\
0 & 0.0732 & 0.0565 & 0 & 0\\
0 & 0.0565 & 0.0597 & 0 & 0\\
0 & 0 & 0 & 0.156 & 0.0824\\
0 & 0 & 0 & 0.0824 & 0.218
\end{bmatrix}
```

Cross-analyte random-effect covariances were not reported and are therefore set to zero in this reconstruction.

## **Residual Unexplained Variability (RUV)**

A proportional error model was used for clinical pharmacology studies, whereas a combined proportional and additive error model was used for Phase 3 study CV181011.

### **Clinical Pharmacology Studies**

```math
C_{obs,ij}
=
C_{pred,ij}(1+\epsilon_{PROP,ij})
```

### **Phase 3 Study CV181011**

```math
C_{obs,ij}
=
C_{pred,ij}(1+\epsilon_{PROP,ij})
+
\epsilon_{ADD,ij}
```

### **Saxagliptin: Parent Model (Table 11)**

| Residual Error | Variance (σ²) | SD | RSE (%) |
|---|---:|---:|---:|
| Proportional, clinical pharmacology | 0.0911 | 0.302 | 6.15 |
| Proportional, Phase 3 | 0.0698 | 0.264 | 8.51 |
| Additive, Phase 3 | 3.48 | 1.87 ng/mL | 26.8 |

### **Saxagliptin: Residual Estimates Reported in Table 12**

| Residual Error | Variance (σ²) | SD | RSE (%) |
|---|---:|---:|---:|
| Proportional, clinical pharmacology | 0.0944 | 0.307 | 5.44 |
| Proportional, Phase 3 | 0.0587 | 0.242 | 8.11 |
| Additive, Phase 3 | 2.81 | 1.68 ng/mL | 24.1 |

### **BMS-510849: Metabolite Model (Table 12)**

| Residual Error | Variance (σ²) | SD | RSE (%) |
|---|---:|---:|---:|
| Proportional, clinical pharmacology | 0.102 | 0.319 | 6.68 |
| Proportional, Phase 3 | 0.0687 | 0.262 | 9.53 |
| Additive, Phase 3 | 7.29 | 2.70 ng/mL | 34.8 |

The primary implementation uses the parent residual estimates from Table 11 and the metabolite-specific residual estimates from Table 12.

The alternative parent residual estimates from Table 12 are available as an optional simulation setting.

### **Residual Error Settings**

| Variable | Value | Description |
|---|---:|---|
| S011 | 0 | Clinical pharmacology study |
| S011 | 1 | Phase 3 study CV181011 |
| PERR | 0 | Parent residual error from Table 11 |
| PERR | 1 | Parent residual error from Table 12 |

## **Model Reconstruction and Simulation**

The parent–metabolite PK model was reconstructed based on the reported parameter estimates in NONMEM and R with the mrgsolve package.

The reconstruction allows:

- Single-dose and multiple-dose simulations.
- Individual and population concentration-time profiles.
- Independent prediction of saxagliptin and BMS-510849 concentrations.
- Investigation of covariate effects.
- Estimation of parent and metabolite systemic exposures.

Both parent and metabolite are simulated within a single linked five-compartment model.

## **NONMEM Code**

```NONMEM
$PROBLEM SAXAGLIPTIN AND BMS-510849 POPPK MODEL
; FDA Clinical Pharmacology Review, NDA 022350, 2009
; Tables 11 and 12

$INPUT ID TIME AMT DV EVID MDV CMT RATE DVID
       WT BSA CRCLP CRCLM FED RACE S011 PERR

$DATA saxagliptin_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN13 TOL=9

$MODEL
COMP=(GUT,DEFDOSE)
COMP=(CENT,DEFOBS)
COMP=(PERI)
COMP=(MCENT)
COMP=(MPERI)

$PK

; Reference covariate values

REFWT   = 84
REFBSA  = 1.9
REFCRCL = 84

; Parent PK parameters

KA = THETA(1)*EXP(THETA(8)*FED+ETA(1))

CL = THETA(2)*(CRCLP/REFCRCL)**THETA(7)
CL = CL*EXP(ETA(2))

V2 = THETA(3)*(BSA/REFBSA)**THETA(6)
V2 = V2*EXP(ETA(3))

V3 = THETA(4)

Q = THETA(5)

; Metabolite PK parameters

CLM = THETA(9)*(CRCLM/REFCRCL)**THETA(13)

CLM = CLM*(WT/REFWT)**THETA(14)

CLM = CLM*EXP(THETA(15)*RACE+ETA(4))

QM = THETA(10)

V2M = THETA(11)*(WT/REFWT)**THETA(16)
V2M = V2M*EXP(ETA(5))

V3M = THETA(12)

; Metabolite formation

FM = THETA(17)

MWR = THETA(18)

; Rate constants

K20 = CL/V2
K23 = Q/V2
K32 = Q/V3

K40 = CLM/V2M
K45 = QM/V2M
K54 = QM/V3M

; Concentration scaling (ng/mL)

S2 = V2/1000
S4 = V2M/1000

$DES

; Parent compartment equations

DADT(1) = -KA*A(1)

DADT(2) = KA*A(1)-K20*A(2)
          -K23*A(2)+K32*A(3)

DADT(3) = K23*A(2)-K32*A(3)

; Metabolite formation and disposition

RM = FM*MWR*K20*A(2)

DADT(4) = RM-K40*A(4)
          -K45*A(4)+K54*A(5)

DADT(5) = K45*A(4)-K54*A(5)

$ERROR

CP = A(2)*1000/V2

CM = A(4)*1000/V2M

IPRED = CP

; Parent observations

IF (DVID.EQ.1) THEN

  IF (PERR.EQ.0) THEN

    IF (S011.EQ.0) THEN
      Y = CP*(1+EPS(1))
    ELSE
      Y = CP*(1+EPS(2))+EPS(3)
    ENDIF

  ELSE

    IF (S011.EQ.0) THEN
      Y = CP*(1+EPS(4))
    ELSE
      Y = CP*(1+EPS(5))+EPS(6)
    ENDIF

  ENDIF

ELSE

; Metabolite observations

  IPRED = CM

  IF (S011.EQ.0) THEN
    Y = CM*(1+EPS(7))
  ELSE
    Y = CM*(1+EPS(8))+EPS(9)
  ENDIF

ENDIF

IRES = DV-IPRED

$THETA

(0,0.776)       ; 1: KA (1/h)
(0,45.3)        ; 2: CL/F (L/h)
(0,151)         ; 3: V2/F (L)
(0,53.8)        ; 4: V3/F (L)
(0,5.74)        ; 5: Q/F (L/h)
0.448           ; 6: BSA effect on V2/F
1.23            ; 7: CRCL effect on CL/F
-0.995          ; 8: Food effect on KA

(0,7.89)        ; 9: CLM/F (L/h)
(0,1.02)        ; 10: QM/F (L/h)
(0,4.23)        ; 11: V2M/F (L)
(0,5.11)        ; 12: V3M/F (L)
0.444           ; 13: CRCL effect on CLM/F
0.656           ; 14: WT effect on CLM/F
-0.304          ; 15: Race effect on CLM/F
0.719           ; 16: WT effect on V2M/F

0.358 FIX       ; 17: Metabolite formation fraction
1.05073 FIX     ; 18: Molecular weight ratio

$OMEGA
0.635           ; ETA_KA

$OMEGA BLOCK(2)
0.0732          ; ETA_CL
0.0565 0.0597   ; ETA_V2

$OMEGA BLOCK(2)
0.156           ; ETA_CLM
0.0824 0.218    ; ETA_V2M

$SIGMA

; Parent model residual error (Table 11)

0.0911          ; EPS(1): Proportional, non-011
0.0698          ; EPS(2): Proportional, 011
3.48            ; EPS(3): Additive, 011

; Alternative parent residual error (Table 12)

0.0944          ; EPS(4): Proportional, non-011
0.0587          ; EPS(5): Proportional, 011
2.81            ; EPS(6): Additive, 011

; Metabolite residual error (Table 12)

0.102           ; EPS(7): Proportional, non-011
0.0687          ; EPS(8): Proportional, 011
7.29            ; EPS(9): Additive, 011

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT DVID
IPRED CP CM IRES
WT BSA CRCLP CRCLM FED RACE S011 PERR
KA CL V2 V3 Q CLM V2M V3M QM FM MWR
NOPRINT ONEHEADER NOAPPEND
FILE=saxagliptin_tab.csv
```

### **NONMEM Dataset Requirements**

| Variable | Description | Unit |
|---|---|---|
| ID | Individual identifier | — |
| TIME | Time | h |
| AMT | Saxagliptin dose | mg |
| DV | Observed concentration | ng/mL |
| EVID | Event identifier | — |
| MDV | Missing dependent variable indicator | — |
| CMT | Compartment identifier | — |
| RATE | Administration rate | mg/h |
| DVID | 1 = saxagliptin; 2 = BMS-510849 | — |
| WT | Body weight | kg |
| BSA | Body surface area | m² |
| CRCLP | Creatinine clearance for parent model | mL/min |
| CRCLM | Creatinine clearance for metabolite model | mL/min |
| FED | 0 = reference; 1 = fed | — |
| RACE | Historical binary race covariate | — |
| S011 | 0 = clinical pharmacology; 1 = study 011 | — |
| PERR | 0 = Table 11; 1 = Table 12 parent RUV | — |

### **Compartment Identifiers**

| CMT | Compartment |
|---:|---|
| 1 | Oral absorption compartment |
| 2 | Saxagliptin central compartment |
| 3 | Saxagliptin peripheral compartment |
| 4 | BMS-510849 central compartment |
| 5 | BMS-510849 peripheral compartment |

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)
library(tidyr)

saxagliptin_pk <- '
$PROB
- Saxagliptin and BMS-510849 parent-metabolite model
- FDA Clinical Pharmacology Review, NDA 022350, 2009
- Tables 11 and 12

$PARAM @annotated

KA           : 0.776 : Absorption rate constant (1/h)
CL           : 45.3  : Apparent parent clearance (L/h)
V2           : 151   : Apparent central parent volume (L)
V3           : 53.8  : Apparent peripheral parent volume (L)
Q            : 5.74  : Parent intercompartmental clearance (L/h)

CLM          : 7.89  : Apparent metabolite clearance (L/h)
V2M          : 4.23  : Apparent central metabolite volume (L)
V3M          : 5.11  : Apparent peripheral metabolite volume (L)
QM           : 1.02  : Metabolite intercompartmental clearance (L/h)

FM           : 0.358 : Fraction for metabolite formation
MW_PARENT    : 315.41 : Molecular weight of saxagliptin (g/mol)
MW_MET       : 331.41 : Molecular weight of BMS-510849 (g/mol)
MWR          : 1.05073 : Molecular weight ratio

WT           : 84    : Body weight (kg)
BSA          : 1.9   : Body surface area (m2)
CRCLP        : 84    : Creatinine clearance for parent (mL/min)
CRCLM        : 84    : Creatinine clearance for metabolite (mL/min)

FED          : 0     : Food effect indicator
RACE         : 0     : Historical race covariate

REF_WT       : 84    : Reference body weight (kg)
REF_BSA      : 1.9   : Reference body surface area (m2)
REF_CRCL     : 84    : Reference creatinine clearance (mL/min)

TH_BSA_V2    : 0.448 : BSA effect on V2
TH_CRCL_CL   : 1.23  : CRCL effect on CL
TH_FED_KA    : -0.995 : Food effect on KA

TH_CRCL_CLM  : 0.444 : CRCL effect on CLM
TH_WT_CLM    : 0.656 : WT effect on CLM
TH_RACE_CLM  : -0.304 : Race effect on CLM
TH_WT_V2M    : 0.719 : WT effect on V2M

S011         : 1     : 0 = clinical pharmacology, 1 = Phase 3 study 011
PERR         : 0     : 0 = Table 11, 1 = Table 12 parent RUV

$CMT @annotated

GUT   : Absorption compartment (mg)
CENT  : Saxagliptin central compartment (mg)
PERI  : Saxagliptin peripheral compartment (mg)
MCENT : BMS-510849 central compartment (mg)
MPERI : BMS-510849 peripheral compartment (mg)

$OMEGA @labels ETA_KA
0.635

$OMEGA @block @labels ETA_CL ETA_V2
0.0732
0.0565 0.0597

$OMEGA @block @labels ETA_CLM ETA_V2M
0.156
0.0824 0.218

$SIGMA @labels EPS_P_PROP1 EPS_P_PROP2 EPS_P_ADD
0.0911
0.0698
3.48

$SIGMA @labels EPS_P_ALT1 EPS_P_ALT2 EPS_P_ALTADD
0.0944
0.0587
2.81

$SIGMA @labels EPS_M_PROP1 EPS_M_PROP2 EPS_M_ADD
0.102
0.0687
7.29

$MAIN

// Parent PK parameters

double KAi = KA *
             exp(TH_FED_KA*FED) *
             exp(ETA_KA);

double CLi = CL *
             pow(CRCLP/REF_CRCL, TH_CRCL_CL) *
             exp(ETA_CL);

double V2i = V2 *
             pow(BSA/REF_BSA, TH_BSA_V2) *
             exp(ETA_V2);

double V3i = V3;

double Qi = Q;

// Metabolite PK parameters

double CLMi = CLM *
              pow(CRCLM/REF_CRCL, TH_CRCL_CLM) *
              pow(WT/REF_WT, TH_WT_CLM) *
              exp(TH_RACE_CLM*RACE) *
              exp(ETA_CLM);

double V2Mi = V2M *
              pow(WT/REF_WT, TH_WT_V2M) *
              exp(ETA_V2M);

double V3Mi = V3M;

double QMi = QM;

// Parent rate constants

double K20 = CLi/V2i;

double K23 = Qi/V2i;

double K32 = Qi/V3i;

// Metabolite rate constants

double K40 = CLMi/V2Mi;

double K45 = QMi/V2Mi;

double K54 = QMi/V3Mi;

$ODE

// Parent drug

dxdt_GUT = -KAi*GUT;

dxdt_CENT = KAi*GUT
            - K20*CENT
            - K23*CENT
            + K32*PERI;

dxdt_PERI = K23*CENT
            - K32*PERI;

// Metabolite formation rate

double RM = FM*MWR*K20*CENT;

// Metabolite disposition

dxdt_MCENT = RM
             - K40*MCENT
             - K45*MCENT
             + K54*MPERI;

dxdt_MPERI = K45*MCENT
             - K54*MPERI;

$TABLE

// Predicted concentrations in ng/mL

double CP_ngmL = 1000.0*CENT/V2i;

double CM_ngmL = 1000.0*MCENT/V2Mi;

double IPRED_P = CP_ngmL;

double IPRED_M = CM_ngmL;

// Parent residual variability

double DV_P;

if(PERR == 0) {

  if(S011 == 0) {

    DV_P = IPRED_P*(1.0 + EPS_P_PROP1);

  } else {

    DV_P = IPRED_P*(1.0 + EPS_P_PROP2)
           + EPS_P_ADD;

  }

} else {

  if(S011 == 0) {

    DV_P = IPRED_P*(1.0 + EPS_P_ALT1);

  } else {

    DV_P = IPRED_P*(1.0 + EPS_P_ALT2)
           + EPS_P_ALTADD;

  }

}

// Metabolite residual variability

double DV_M;

if(S011 == 0) {

  DV_M = IPRED_M*(1.0 + EPS_M_PROP1);

} else {

  DV_M = IPRED_M*(1.0 + EPS_M_PROP2)
         + EPS_M_ADD;

}

// Molar concentrations (nmol/L)

double CP_nM = CP_ngmL*1000.0/MW_PARENT;

double CM_nM = CM_ngmL*1000.0/MW_MET;

$CAPTURE

CP_ngmL CM_ngmL
CP_nM CM_nM
IPRED_P IPRED_M DV_P DV_M
KAi CLi V2i V3i Qi
CLMi V2Mi V3Mi QMi
K20 K23 K32 K40 K45 K54
FM MWR WT BSA CRCLP CRCLM FED RACE S011 PERR
'

mod <- mcode("saxagliptin_pk", saxagliptin_pk)
```

## **Simulation Example**

### **Single-Dose Administration**

```r
mod_typical <- mod %>%
  zero_re()

dose_event <- ev(
  amt = 5,
  cmt = 1
)

out_sd <- mod_typical %>%
  mrgsim(
    events = dose_event,
    end = 48,
    delta = 0.1
  ) %>%
  as_tibble()

out_sd %>%
  select(time, CP_ngmL, CM_ngmL) %>%
  pivot_longer(
    cols = c(CP_ngmL, CM_ngmL),
    names_to = "Analyte",
    values_to = "Concentration"
  ) %>%
  mutate(
    Analyte = recode(
      Analyte,
      CP_ngmL = "Saxagliptin",
      CM_ngmL = "5-Hydroxysaxagliptin"
    )
  ) %>%
  ggplot(aes(time, Concentration, color = Analyte)) +
  geom_line(linewidth = 1) +
  labs(
    x = "Time (h)",
    y = "Plasma concentration (ng/mL)",
    color = "Analyte"
  ) +
  theme_classic()
```

### **Multiple-Dose Administration**

```r
dose_event <- ev(
  amt = 5,
  ii = 24,
  addl = 9,
  cmt = 1
)

out_md <- mod_typical %>%
  mrgsim(
    events = dose_event,
    end = 240,
    delta = 0.1
  ) %>%
  as_tibble()

out_md %>%
  select(time, CP_ngmL, CM_ngmL) %>%
  pivot_longer(
    cols = c(CP_ngmL, CM_ngmL),
    names_to = "Analyte",
    values_to = "Concentration"
  ) %>%
  mutate(
    Analyte = recode(
      Analyte,
      CP_ngmL = "Saxagliptin",
      CM_ngmL = "5-Hydroxysaxagliptin"
    )
  ) %>%
  ggplot(aes(time, Concentration, color = Analyte)) +
  geom_line(linewidth = 1) +
  labs(
    x = "Time (h)",
    y = "Plasma concentration (ng/mL)",
    color = "Analyte"
  ) +
  theme_classic()
```

## **Note**

- Saxagliptin is predominantly metabolized by CYP3A4/5 to its pharmacologically active metabolite, 5-hydroxysaxagliptin (BMS-510849).

- Both saxagliptin and BMS-510849 contribute to DPP-4 inhibition. Therefore, parent drug concentrations alone may not fully represent the systemic exposure of pharmacologically active compounds.

- Renal function was identified as a covariate affecting apparent clearance of both the parent drug and active metabolite.

- The original analysis used sequential parent–metabolite modeling rather than a simultaneous estimation of all PK parameters. A linked model was implemented here for simulation purposes.

- The original sponsor report and its complete NONMEM control streams were not available in the retrieved regulatory documentation. The covariate functional forms, metabolite formation equation, and molecular-weight correction are provisional reconstruction assumptions.

- The fixed fraction of 0.358 is a model scaling parameter and should not be interpreted as an independently estimated absolute metabolic fraction.

- Although CYP3A4/5 is involved in metabolite formation, the model does not explicitly account for enzyme inhibition, induction, or variable metabolic formation.

- The original race covariate combines several heterogeneous populations into a single category, limiting its interpretation and generalizability.

- The original model parameters should be applied cautiously outside the investigated covariate ranges.

- The reconstructed model has not been independently validated against the original patient-level dataset and is intended for research simulations rather than clinical dosing decisions.

Updated 12/15/2026, by Merilyn.

