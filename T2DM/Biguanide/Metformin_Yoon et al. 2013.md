# **Metformin – Yoon et al. (2013)**

**Drug class:** Biguanide

**Model type:** PopPK model - OCT - transporters

**Patient population:** Healthy Korean male (n = 96)

**Model implementation:** R (mrgsolve), NONMEM

**Formulation:** IR metformin

## **Original Publication**

```
Yoon H, Cho HY, Yoo HD, Kim SM, Lee YB. Influences of organic cation transporter polymorphisms on the population pharmacokinetics of metformin in healthy subjects. AAPS J. 2013;15(2):571–580. DOI: [10.1208/s12248-013-9460-z](https://doi.org/10.1208/s12248-013-9460-z)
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

| Baseline Characteristics | Mean ± SD | Range |
|---|---|---|
| Age (years) | 22.41 ± 2.43 | 19–31 |
| Body weight (kg) | 67.74 ± 8.24 | 53.1–95.6 |

| Study Characteristics | Value |
|---|---|
| Sample size | 96 |
| Male | 96 (100%) |
| Female | 0 |
| Ethnicity | Korean |
| Patient population | Healthy volunteers |
| Study design | Retrospective analysis of 5 bioequivalence studies |
| Dose | Single oral dose of 500 mg |
| Formulation | IR metformin |
| Administration | Fasting |

## **Structural Model**
- One-compartment model with first-order absorption and elimination, absorption lag time.
- OCT2 and OCTN1 are genetic polymorphisms as covariate effects on CL/F, and BW as a covariate on V/F.

## **Model Structure**

```mermaid
flowchart TD
    DOSE[Oral dose] -->|TLAG| GUT[Absorption compartment]
    GUT -->|Ka| CENT[Central compartment]
    CENT -->|CL/V| ELIM[Elimination]

    WT[Body weight] -.->|V/F| CENT
    OCT2[OCT2-808G>T] -.->|CL/F| ELIM
    OCTN1[OCTN1-917C>T] -.->|CL/F| ELIM
```

## **Model Equations**

```math
\frac{dA_{GUT}}{dt}
=
-K_a A_{GUT}
```

```math
\frac{dA_{CENT}}{dt}
=
K_a A_{GUT}
-
\frac{CL/F}{V/F}A_{CENT}
```

```math
C_p =
\frac{1000 \times A_{CENT}}{V/F}
```

```math
A_{GUT}((t+T_{lag})^+)
=
A_{GUT}((t+T_{lag})^-)+Dose
```

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| KA | Absorption rate constant | 0.248 | h⁻¹ | 3.00 |
| CL/F | Apparent clearance | 136 | L/h | 18.4 |
| V/F | Apparent volume of distribution | 112 | L | 6.88 |
| TLAG | Absorption lag time | 0.182 | h | 9.78 |
| THETA_OCT2 | Effect of OCT2-808G>T on CL/F | -0.248 | — | 15.8 |
| THETA_OCTN1 | Effect of OCTN1-917C>T on CL/F | -0.234 | — | 61.1 |
| THETA_BW | Effect of body weight on V/F | 0.0183 | kg⁻¹* | 42.8 |
| REF_WT | Reference body weight | 67.74* | kg | — |

## **Covariates**

| Covariate | Associated PK Parameter | 
|---|---|
| OCT2-808G>T | CL/F | 
| OCTN1-917C>T | CL/F | 
| Body weight (WT) | V/F | 

```math
(CL/F)_i =
136
\times
(1-0.248 \times OCT2_i)
\times
(1-0.234 \times OCTN1_i)
\times
e^{\eta_{CL}}
```

```math
(V/F)_i =
112
\times
[1+0.0183 \times (WT_i-67.74)]
\times
e^{\eta_V}
```

```math
K_{a,i}
=
0.248 \times e^{\eta_{KA}}
```

```math
T_{lag,i}
=
0.182 \times e^{\eta_{TLAG}}
```

## **Pharmacogenetic Covariates**

### **Genotype-Specific Population Clearance**

| OCT2 | OCTN1 | Typical CL/F (L/h) | Change in CL/F (%) |
|---|---|---:|---:|
| Wild type | Wild type | 136.00 | Reference |
| Variant | Wild type | 102.27 | -24.8 |
| Wild type | Variant | 104.18 | -23.4 |
| Variant | Variant | 78.34 | -42.4 |

### **Theoretical Effect on Systemic Exposure**

```math
AUC_{0-\infty} =
\frac{Dose}{CL/F}
```

```math
AUC_{ratio}
=
\frac{(CL/F)_{WT}}{(CL/F)_{variant}}
```

| OCT2 | OCTN1 | Relative AUC | Change in AUC (%) |
|---|---|---:|---:|
| Wild type | Wild type | 1.000 | Reference |
| Variant | Wild type | 1.330 | +33.0 |
| Wild type | Variant | 1.305 | +30.5 |
| Variant | Variant | 1.736 | +73.6 |


## **IIV**

```math
P_i =
P_{TV} \times e^{\eta_i}
```

```math
\eta \sim N(0,\Omega)
```

| Parameter | Variance (ω²) | ETA SD | RSE (%) | Shrinkage (%) |
|---|---:|---:|---:|---:|
| CL/F | 0.0800 | 0.283 | 13.4 | 1.20 |
| V/F | 0.295 | 0.543 | 15.4 | 11.7 |
| KA | 0.0572 | 0.239 | 9.63 | 12.0 |
| TLAG | 0.281 | 0.530 | 24.6 | 24.8 |

### **Variance-Covariance Matrix**

Random effect order: ETA_CL, ETA_V, ETA_KA, ETA_TLAG.

```math
\Omega =
\begin{bmatrix}
0.0800 & 0 & 0 & 0 \\
0 & 0.295 & 0 & 0 \\
0 & 0 & 0.0572 & 0 \\
0 & 0 & 0 & 0.281
\end{bmatrix}
```

## **IOV**

None. 

## **RUV**

```math
C_{obs}
=
C_{pred}(1+\epsilon_{PROP})
```

```math
\epsilon_{PROP}
\sim N(0,\sigma^2_{PROP})
```

| Parameter | Estimate | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| Proportional residual error variance (σ²) | 0.0291 | 8.25 | 0.0292 (0.0250–0.0340) |
| Proportional residual error SD | 0.1706 | — | — |
| Proportional residual error (%) | 17.06 | — | — |


## **Model Reconstruction and Simulation**

The Yoon PopPK model was reconstructed based on the reported PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations, genotype-specific concentration-time profiles, and derivation of systemic metformin exposure.

## **NONMEM Code**

```
$PROBLEM YOON METFORMIN POPPK MODEL 2013

$INPUT ID TIME AMT DV EVID MDV CMT RATE WT OCT2 OCTN1

$DATA metformin_yoon_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN2 TRANS2

$PK
TVKA   = THETA(1)
TVCL   = THETA(2)
TVV    = THETA(3)
TVTLAG = THETA(4)
THOCT2  = THETA(5)
THOCTN1 = THETA(6)
THBW    = THETA(7)
REFWT = 67.74
KA = TVKA*EXP(ETA(3))
CL = TVCL*(1+THOCT2*OCT2)
CL = CL*(1+THOCTN1*OCTN1)
CL = CL*EXP(ETA(1))
V = TVV*(1+THBW*(WT-REFWT))
V = V*EXP(ETA(2))
TLAG = TVTLAG*EXP(ETA(4))
ALAG1 = TLAG
S2 = V/1000

$ERROR
IPRED = F
Y = IPRED*(1+EPS(1))

$THETA
(0,0.248)     ; KA (1/h)
(0,136)       ; CL/F (L/h)
(0,112)       ; V/F (L)
(0,0.182)     ; TLAG (h)
-0.248        ; OCT2 effect on CL/F
-0.234        ; OCTN1 effect on CL/F
0.0183        ; Body weight effect on V/F

$OMEGA
0.0800        ; ETA_CL
0.295         ; ETA_V
0.0572        ; ETA_KA
0.281         ; ETA_TLAG

$SIGMA
0.0291        ; Proportional residual variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT IPRED
WT OCT2 OCTN1 KA CL V TLAG
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_yoon_tab.csv
```

## **R Code**

```
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Yoon et al. metformin 

$PARAM @annotated

KA         : 0.248  : Absorption rate constant (1/h)
CL         : 136    : Apparent clearance (L/h)
V          : 112    : Apparent volume of distribution (L)
TLAG       : 0.182  : Absorption lag time (h)
WT         : 67.74  : Body weight (kg)
REF_WT     : 67.74  : Provisional reference weight (kg)
OCT2       : 0      : OCT2 variant carrier (0 or 1)
OCTN1      : 0      : OCTN1 variant carrier (0 or 1)

THETA_OCT2  : -0.248 : OCT2 effect on CL/F
THETA_OCTN1 : -0.234 : OCTN1 effect on CL/F
THETA_BW    : 0.0183 : Body weight effect on V/F

$CMT @annotated

GUT  : Absorption compartment (mg)
CENT : Central compartment (mg)

$OMEGA @labels ETA_CL ETA_V ETA_KA ETA_TLAG

0.0800
0.295
0.0572
0.281

$SIGMA @labels EPS_PROP

0.0291

$MAIN

double KAi = KA * exp(ETA_KA);

double CLi = CL *
             (1.0 + THETA_OCT2 * OCT2) *
             (1.0 + THETA_OCTN1 * OCTN1) *
             exp(ETA_CL);

double Vi = V *
            (1.0 + THETA_BW * (WT - REF_WT)) *
            exp(ETA_V);

double TLAGi = TLAG * exp(ETA_TLAG);

ALAG_GUT = TLAGi;

$ODE

dxdt_GUT = -KAi * GUT;

dxdt_CENT = KAi * GUT
            - (CLi/Vi) * CENT;

$TABLE

capture CP_ngmL = 1000.0 * CENT/Vi;

capture IPRED = CP_ngmL;

capture DV = IPRED * (1.0 + EPS_PROP);

$CAPTURE
KAi CLi Vi TLAGi
WT OCT2 OCTN1
'

mod <- mcode("metformin_yoon_pk", metformin_pk)
```


## **Note**
Updated 12/11/2026, by Merilyn.

