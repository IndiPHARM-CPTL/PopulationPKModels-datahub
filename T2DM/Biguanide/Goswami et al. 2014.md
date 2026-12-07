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

## **Model**

```mermaid
flowchart LR
    A[Transit compartment] -->|Ktr| B[Absorption compartment]
    B -->|Ka| C["Central compartment (Vc/F)"]
    C -->|Q/Vc| D["Peripheral compartment (Vp/F)"]
    D -->|Q/Vp| C
    C -->|CL/Vc| E["Elimination (CL/F)"]

    Q["Intercompartmental clearance (Q/F)"]
    Q -.- C
    Q -.- D

    WT([Body weight]) -.-> C
    OCT3([SLC22A3 - rs555754]) -.-> C
    OCT2([SLC22A2 - rs316019]) -.-> C

    MATE2([SLC47A2 - rs12943590]) -.-> Q
    ETH([Ethnicity]) -.-> Q
    ETH -.-> E

    CRCL([CrCL]) -.-> E
    SP1([SP1 - rs784888]) -.-> E

    classDef compartment fill:#F5D5B8,stroke:#B67A48,color:#000
    classDef genetic fill:#D4E7BE,stroke:#648C45,color:#000
    classDef demographic fill:#C5E5ED,stroke:#438B9E,color:#000
    classDef parameter fill:#F0F0F0,stroke:#777,color:#000

    class A,B,C,D compartment
    class OCT3,OCT2,MATE2,SP1 genetic
    class WT,ETH,CRCL demographic
    class Q,E parameter
```

**Figure.** Schematic representation of the metformin popPK model adapted from Goswami et al. (2014). 

## **Model Equations**

Transit compartment:

```math
\frac{dA_{TR}}{dt} = -K_{tr}A_{TR}
```

Absorption compartment:

```math
\frac{dA_{GUT}}{dt} =
K_{tr}A_{TR}-K_aA_{GUT}
```

Central compartment:

```math
\frac{dA_{CENT}}{dt} =
K_aA_{GUT}
-\frac{CL}{V_c}A_{CENT}
-\frac{Q}{V_c}A_{CENT}
+\frac{Q}{V_p}A_{PERI}
```

Peripheral compartment:

```math
\frac{dA_{PERI}}{dt} =
\frac{Q}{V_c}A_{CENT}
-\frac{Q}{V_p}A_{PERI}
```

Plasma concentration (ng/mL):

```math
C_p = \frac{1000 \times A_{CENT}}{V_c}
```

For this explicit one-transit-compartment reconstruction:

```math
K_{tr} = \frac{1}{MTT}
```

```math
K_{tr} = \frac{1}{0.207} = 4.831\ h^{-1}
```

The conversion from MTT to Ktr assumes one transfer step
before the first-order absorption compartment. The exact
parameterization should be verified against the original
NONMEM control stream.

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) | Bootstrap Median (90% CI) |
|---|---|---:|---|---:|---|
| CL/F | Apparent clearance | 78.4 | L/h | 6 | 77.5 (70–87) |
| Vc/F | Apparent central volume | 76.8 | L | 15 | 76.7 (53–95) |
| Q/F | Apparent intercompartmental clearance | 18.1 | L/h | 9 | 18.8 (16–32) |
| Vp/F | Apparent peripheral volume | 413 | L | 43 | 419 (286–3293) |
| MTT | Mean transit time | 0.207 | h | 24 | 0.2033 (0.14–0.37) |
| KA | Absorption rate constant | 0.312 | h⁻¹ | 5 | 0.31 (0.28–0.34) |
| KTR | Transit rate constant (derived) | 4.831 | h⁻¹ | — | — |
| REF_WT | Reference body weight | 75 | kg | — | — |
| REF_CRCL | Reference creatinine clearance | 112 | mL/min | — | — |

## **Covariates**

| Covariate | Gene | Associated PK Parameter | Relationship |
|---|---|---|---|
| Creatinine clearance (CrCL) | — | CL/F | Linear, centered |
| Ethnicity | — | CL/F | Categorical |
| rs784888 | SP1 | CL/F | Allele dosage |
| Body weight (WT) | — | Vc/F | Linear, centered |
| rs555754 | SLC22A3 (OCT3) | Vc/F | Allele dosage |
| rs316019 | SLC22A2 (OCT2) | Vc/F | Genotype-dependent effect |
| rs12943590 | SLC47A2 (MATE2) | Q/F | Genotype-dependent effect |
| Ethnicity | — | Q/F | Categorical |

### **Apparent Clearance**

```math
(CL/F)_i =
78.4
\times [1+\theta_{CRCL}(CRCL_i-112)]
\times [1+\theta_{ETH,CL}]
\times [1+\theta_{SP1}SP1_i]
\times e^{\eta_{CL}}
```

The reference value represents an African American
individual with CrCL of 112 mL/min and the reference
CC genotype for rs784888.

The rs784888 G allele was associated with an approximately
12% reduction in CL/F per additional allele.

```math
\theta_{SP1} \approx -0.12
```

| rs784888 Genotype | G Allele Dosage | Relative CL/F |
|---|---:|---:|
| CC | 0 | 1.00 |
| CG | 1 | 0.88 |
| GG | 2 | 0.76 |

### **Central Volume of Distribution**

```math
(V_c/F)_i =
76.8
\times [1+\theta_{OCT3}OCT3_i]
\times [1+\theta_{WT}(WT_i-75)]
\times [1+\theta_{OCT2}]
\times e^{\eta_{VC}}
```

### **Intercompartmental Clearance**

```math
(Q/F)_i =
18.1
\times [1+\theta_{MATE2}]
\times [1+\theta_{ETH,Q}]
\times e^{\eta_Q}
```

### **Peripheral Volume of Distribution**

```math
(V_p/F)_i = 413
```

### **Reported Ethnicity Effects**

African American was the reference category in the
original model.

| Ethnicity | Relative CL/F | Relative Q/F |
|---|---:|---:|
| African American | 1.00 | 1.00 |
| European American | Approximately 0.74 | Approximately 0.54 |
| Asian American | Approximately 0.78 | Not available as an exact coefficient |

These values are approximate effect sizes described
in the publication, rather than verified estimates
from the original NONMEM control stream.

### **Covariate Reconstruction Status**

| Covariate Coefficient | Value | Status |
|---|---:|---|
| THETA_CRCL | Not available | Pending |
| THETA_WT | Not available | Pending |
| THETA_SP1 | Approximately -0.12 | Reconstructed from reported effect |
| THETA_OCT3 | Not available | Pending |
| THETA_OCT2 | Not available | Pending |
| THETA_MATE2 | Not available | Pending |
| THETA_ETH_CL | Ethnicity-specific | Approximate effects available |
| THETA_ETH_Q | Ethnicity-specific | Partially available |

## **IIV**

Interindividual variability was implemented using
exponential random effects.

```math
P_i = P_{TV,i}\times e^{\eta_i}
```

The original publication labels IIV as percentage
variance. Accordingly, these values were divided
by 100 to obtain the provisional ETA variances.

| Parameter | Reported IIV (% variance) | Variance (ω²) | RSE (%) | Bootstrap Median (90% CI) |
|---|---:|---:|---:|---|
| CL/F | 50 | 0.50 | 10 | 50 (40–60) |
| Vc/F | 45 | 0.45 | 13 | 45 (34–64) |
| Q/F | 41 | 0.41 | 23 | 40 (27–49) |

No IIV was reported for KA, MTT, or Vp/F.

### **Correlation between PK Parameters**

| Correlated Parameters | Correlation Coefficient |
|---|---:|
| ETA_CL and ETA_VC | 0.05 |

Covariance calculation:

```math
\mathrm{Cov}(\eta_{CL},\eta_{VC})
=
\rho_{CL,VC}\sqrt{\omega^2_{CL}}
\sqrt{\omega^2_{VC}}
```

```math
\mathrm{Cov}(\eta_{CL},\eta_{VC})
=
0.05 \times \sqrt{0.50}
\times \sqrt{0.45}
= 0.023717
```

Variance-covariance matrix:

```math
\Omega =
\begin{bmatrix}
0.50 & 0.023717 & 0 \\
0.023717 & 0.45 & 0 \\
0 & 0 & 0.41
\end{bmatrix}
```

The ETA order is CL/F, Vc/F, and Q/F.

## **Residual Unexplained Variability (RUV)**

A combined additive and proportional residual error
model was implemented separately for each study.

```math
C_{obs,ij} =
C_{pred,ij}(1+\epsilon_{PROP,ij})
+\epsilon_{ADD,ij}
```

| Study | Additive Error (reported) | Proportional Error (%) |
|---|---:|---:|
| 6112/6113 | 0.02 | 14 |
| 865 | 0.01 | 12 |
| 787 | 0.01 | 21 |
| Patient data | 0.01 | 20 |

Assuming the reported additive errors are standard
deviations in mg/L:

```math
\sigma^2_{ADD} =
(SD_{ADD}\times1000)^2
```

```math
\sigma^2_{PROP} =
\left(\frac{CV_{PROP}}{100}\right)^2
```

| Study | Additive SD (ng/mL) | Additive Variance (ng/mL)² | Proportional SD | Proportional Variance |
|---|---:|---:|---:|---:|
| 6112/6113 | 20 | 400 | 0.14 | 0.0196 |
| 865 | 10 | 100 | 0.12 | 0.0144 |
| 787 | 10 | 100 | 0.21 | 0.0441 |
| Patient data | 10 | 100 | 0.20 | 0.0400 |

Study identifier:

| STUDY | Population |
|---|---|
| 1 | Studies 6112/6113 |
| 2 | Study 865 |
| 3 | Study 787 |
| 4 | Patient data |

Study 787 is listed in Table 2, whereas Table 1 and
the Methods section refer to Study 767. This discrepancy
requires confirmation.

## **NONMEM Code**

```nonmem
$PROBLEM GOSWAMI METFORMIN POPPK MODEL 2014
; Partial reconstruction

$INPUT ID TIME AMT DV EVID MDV CMT RATE WT CRCL
SP1 OCT3 FOCT2 FMATE2 FETHCL FETHQ STUDY

$DATA metformin_goswami_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN13 TOL=9

$MODEL
COMP=(TRN,DEFDOSE)
COMP=(GUT)
COMP=(CENT,DEFOBS)
COMP=(PERI)

$PK

TVCL  = THETA(1)
TVVC  = THETA(2)
TVQ   = THETA(3)
TVVP  = THETA(4)
MTT   = THETA(5)
KA    = THETA(6)

REFWT   = 75
REFCRCL = 112

; Unreported coefficients
; Zero disables the corresponding covariate effect

BCRCL = THETA(7)
BWT   = THETA(8)
BOCT3 = THETA(9)

; Approximate reported SP1 effect

BSP1 = THETA(10)

; Covariate factors

FCRCL = 1+BCRCL*(CRCL-REFCRCL)
FWT   = 1+BWT*(WT-REFWT)
FSP1  = 1+BSP1*SP1
FOCT3 = 1+BOCT3*OCT3

CL = TVCL*FCRCL*FETHCL*FSP1*EXP(ETA(1))

VC = TVVC*FWT*FOCT3*FOCT2*EXP(ETA(2))

Q = TVQ*FMATE2*FETHQ*EXP(ETA(3))

VP = TVVP

KTR = 1/MTT

; Concentration in ng/mL

S3 = VC/1000

$DES

DADT(1) = -KTR*A(1)

DADT(2) = KTR*A(1)-KA*A(2)

DADT(3) = KA*A(2)
           -(CL/VC)*A(3)
           -(Q/VC)*A(3)
           +(Q/VP)*A(4)

DADT(4) = (Q/VC)*A(3)
           -(Q/VP)*A(4)

$ERROR

IPRED = F

ADD  = 20
PROP = 0.14

IF (STUDY.EQ.2) THEN
 ADD  = 10
 PROP = 0.12
ENDIF

IF (STUDY.EQ.3) THEN
 ADD  = 10
 PROP = 0.21
ENDIF

IF (STUDY.EQ.4) THEN
 ADD  = 10
 PROP = 0.20
ENDIF

Y = IPRED*(1+PROP*EPS(2))+ADD*EPS(1)

IRES = DV-IPRED

$THETA

(0,78.4)       ; CL/F (L/h)
(0,76.8)       ; Vc/F (L)
(0,18.1)       ; Q/F (L/h)
(0,413)        ; Vp/F (L)
(0,0.207)      ; MTT (h)
(0,0.312)      ; KA (1/h)

0 FIX          ; CRCL coefficient unavailable
0 FIX          ; WT coefficient unavailable
0 FIX          ; OCT3 coefficient unavailable
-0.12 FIX      ; Approximate SP1 effect per G allele

$OMEGA BLOCK(2)

0.50
0.023717 0.45

$OMEGA

0.41           ; ETA_Q

$SIGMA

1 FIX          ; Standardized additive error
1 FIX          ; Standardized proportional error

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED IRES WT CRCL STUDY
SP1 OCT3 FOCT2 FMATE2 FETHCL FETHQ
CL VC Q VP KA KTR MTT ADD PROP
NOPRINT ONEHEADER
FILE=metformin_goswami_tab.csv
```

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '

$PROB
- Goswami model 2014
- Partial reconstruction

$PARAM @annotated

CL  : 78.4  : Apparent clearance (L/h)
VC  : 76.8  : Central volume of distribution (L)
Q   : 18.1  : Intercompartmental clearance (L/h)
VP  : 413   : Peripheral volume of distribution (L)
MTT : 0.207 : Mean transit time (h)
KA  : 0.312 : Absorption rate constant (1/h)

WT       : 75  : Body weight (kg)
CRCL     : 112 : Creatinine clearance (mL/min)

REF_WT   : 75  : Reference body weight (kg)
REF_CRCL : 112 : Reference creatinine clearance (mL/min)

SP1      : 0 : rs784888 G allele dosage
OCT3     : 0 : rs555754 allele dosage

B_CRCL   : 0     : CrCL coefficient unavailable
B_WT     : 0     : WT coefficient unavailable
B_OCT3   : 0     : OCT3 coefficient unavailable
B_SP1    : -0.12 : Approximate SP1 coefficient

FOCT2    : 1 : OCT2 genotype multiplier on Vc
FMATE2   : 1 : MATE2 genotype multiplier on Q

FETHCL   : 1 : Ethnicity multiplier on CL
FETHQ    : 1 : Ethnicity multiplier on Q

STUDY    : 4 : Study identifier

$CMT @annotated

TRN  : Transit compartment (mg)
GUT  : Absorption compartment (mg)
CENT : Central compartment (mg)
PERI : Peripheral compartment (mg)

$OMEGA @block @labels ETA_CL ETA_VC

0.50
0.023717 0.45

$OMEGA @labels ETA_Q

0.41

$SIGMA @labels EPS_ADD EPS_PROP

1
1

$MAIN

double KTR = 1.0/MTT;

double KAi = KA;

double FCRCL = 1.0+B_CRCL*(CRCL-REF_CRCL);

double FWT = 1.0+B_WT*(WT-REF_WT);

double FSP1 = 1.0+B_SP1*SP1;

double FOCT3 = 1.0+B_OCT3*OCT3;

double CLi = CL *
             FCRCL *
             FETHCL *
             FSP1 *
             exp(ETA_CL);

double VCi = VC *
             FWT *
             FOCT3 *
             FOCT2 *
             exp(ETA_VC);

double Qi = Q *
            FMATE2 *
            FETHQ *
            exp(ETA_Q);

double VPi = VP;

// Study-specific residual errors

double ADD_SD = 20.0;
double PROP_SD = 0.14;

if(STUDY == 2) {

  ADD_SD = 10.0;
  PROP_SD = 0.12;

}

if(STUDY == 3) {

  ADD_SD = 10.0;
  PROP_SD = 0.21;

}

if(STUDY == 4) {

  ADD_SD = 10.0;
  PROP_SD = 0.20;

}

$ODE

dxdt_TRN = -KTR*TRN;

dxdt_GUT = KTR*TRN-KAi*GUT;

dxdt_CENT = KAi*GUT
            - (CLi/VCi)*CENT
            - (Qi/VCi)*CENT
            + (Qi/VPi)*PERI;

dxdt_PERI = (Qi/VCi)*CENT
            - (Qi/VPi)*PERI;

$TABLE

capture CP_ngmL = 1000.0*CENT/VCi;

capture IPRED = CP_ngmL;

capture DV = IPRED *
             (1.0+PROP_SD*EPS_PROP)
             + ADD_SD*EPS_ADD;

$CAPTURE

CLi VCi Qi VPi KAi KTR
WT CRCL MTT SP1 OCT3
FCRCL FWT FSP1 FOCT3 FOCT2 FMATE2
FETHCL FETHQ STUDY ADD_SD PROP_SD

'

mod <- mcode("metformin_goswami_pk", metformin_pk)
```


## **Note**

By Merilyn Xie, on 12/7/2026
