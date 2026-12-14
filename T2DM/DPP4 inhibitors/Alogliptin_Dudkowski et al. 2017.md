# **Alogliptin – Dudkowski et al. (2017)**

**Drug class:** DPP-4 inhibitor

**Model type:** PopPK model reconstructed from a PK/PD model

**Patient population:** Pediatric and adult patients with T2DM (n = 46)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

Dudkowski C, Tsai M, Liu J, Zhao Z, Schmidt E, Xie J.
The pharmacokinetics and pharmacodynamics of alogliptin in children, 
adolescents, and adults with type 2 diabetes mellitus.
Eur J Clin Pharmacol. 2017;73(3):279–288.

DOI: [10.1007/s00228-016-2175-1](https://doi.org/10.1007/s00228-016-2175-1)

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026).
*PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software].

[GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)

## **Study Population**

A total of 46 patients with T2DM were enrolled, including 24 pediatric patients and 22 adult patients. Of these, 45 patients completed the study.

| Baseline Characteristics | Children 12.5 mg | Children 25 mg | Adolescents 12.5 mg | Adolescents 25 mg | Adults 25 mg |
|---|---:|---:|---:|---:|---:|
| Sample size | 5 | 4 | 8 | 7 | 22 |
| Male | 1 | 1 | 2 | 2 | 6 |
| Female | 4 | 3 | 6 | 5 | 16 |
| Age (years) | 12.4 (0.89) | 12.0 (0.82) | 15.4 (0.92) | 15.1 (0.69) | 51.3 (8.24) |
| Body weight (kg) | 86.62 (13.98) | 98.90 (11.96) | 116.28 (33.16) | 103.71 (17.10) | 92.25 (16.45) |
| BMI (kg/m²) | 33.22 (4.62) | 36.16 (3.42) | 40.92 (9.19) | 36.46 (6.76) | 32.84 (4.49) |
| CrCL | 111.46 (11.53) | 114.84 (30.09) | 124.88 (23.78) | 112.63 (30.75) | 87.69 (21.50) |

Continuous variables are presented as mean (SD).

- Children: 10 to <14 years.
- Adolescents: 14 to <18 years.
- Adults: 18–65 years (eligibility range).
- CrCL was expressed in mL/min/1.73 m² in pediatric patients and mL/min in adult patients.

## **Structural Model**

- Two-compartment model: first-order absorption and elimination.
- Separate absorption rate constants and apparent clearance estimates for pediatric and adult patients.
- Body weight as an allometric covariate.
- Exponential interindividual variability on CL/F and V2/F.
- Combined proportional and additive residual error model in the reconstructed implementation.

```mermaid
flowchart LR
    A["Absorption compartment"] -->|Ka| B["Central compartment (V2)"]
    B -->|Q/V2| C["Peripheral compartment (V3)"]
    C -->|Q/V3| B
    B -->|CL/V2| D["Elimination"]
    WT["Body weight"] -.-> B
    WT -.-> C
    AGE["Adult/Pediatric"] -.-> A
    AGE -.-> D
```

## **Model Equations**

CL, V2, V3, and Q represent apparent pharmacokinetic parameters following oral administration.

```math
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
```

```math
\frac{dA_{CENT}}{dt} =
K_a A_{GUT}
-\frac{CL}{V_2}A_{CENT}
-\frac{Q}{V_2}A_{CENT}
+\frac{Q}{V_3}A_{PERIPH}
```

```math
\frac{dA_{PERIPH}}{dt} =
\frac{Q}{V_2}A_{CENT}
-\frac{Q}{V_3}A_{PERIPH}
```

```math
C_p = \frac{1000 \times A_{CENT}}{V_2}
```

The alogliptin dose is expressed in mg, time in hours, and plasma concentration in ng/mL.

## **Population PK Parameters**

The PK parameter estimates used in this reconstruction are summarized below.

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| KA_PED | Pediatric absorption rate constant | 0.590 | h⁻¹ |
| KA_ADULT | Adult absorption rate constant | 1.66 | h⁻¹ |
| CL_PED | Pediatric apparent clearance | 14.4 | L/h |
| CL_ADULT | Adult apparent clearance | 13.0 | L/h |
| V2/F | Apparent central volume of distribution | 125 | L |
| V3/F | Apparent peripheral volume of distribution | 117 | L |
| Q/F | Apparent intercompartmental clearance | 11.7 | L/h |
| POW_CL | Body weight exponent on CL/F | 0.75 | — |
| POW_V | Body weight exponent on volume | 1 | — |
| POW_Q | Body weight exponent on Q/F (provisional) | 0.75 | — |
| REF_WT | Reference body weight | 70 | kg |

Numerical estimates were retained from the supplied reconstruction and require independent verification against Supplemental Table 1.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Pediatric/adult classification | KA | Categorical |
| Pediatric/adult classification | CL/F | Categorical |
| Body weight | CL/F | Allometric |
| Body weight | V2/F, V3/F | Linear (compartment-specific implementation provisional) |
| Body weight | Q/F | Allometric (provisional) |

### **Pediatric and Adult Population Classification**

| ADULT | Patient Population | KA (h⁻¹) | CL/F (L/h) |
|---:|---|---:|---:|
| 0 | Pediatric | 0.590 | 14.4 |
| 1 | Adult | 1.66 | 13.0 |

### **Individual Clearance**

Pediatric population:

```math
(CL/F)_i =
14.4
\times \left(\frac{WT_i}{70}\right)^{0.75}
\times e^{\eta_{CL}}
```

Adult population:

```math
(CL/F)_i =
13.0
\times \left(\frac{WT_i}{70}\right)^{0.75}
\times e^{\eta_{CL}}
```

### **Individual Central Volume of Distribution**

```math
(V_2/F)_i =
125
\times \left(\frac{WT_i}{70}\right)
\times e^{\eta_{V2}}
```

### **Individual Peripheral Volume of Distribution**

```math
(V_3/F)_i =
117
\times \left(\frac{WT_i}{70}\right)
```

### **Individual Intercompartmental Clearance**

```math
(Q/F)_i =
11.7
\times \left(\frac{WT_i}{70}\right)^{0.75}
```

Body weight is expressed in kg and normalized to a reference body weight of 70 kg.

The original publication describes allometric scaling of clearance and volume of distribution. The application of scaling to Q/F and both compartmental volumes is provisional in this reconstruction.

## **Interindividual Variability (IIV)**

Interindividual variability was implemented using exponential random effects.

```math
P_i = TVP \times e^{\eta_i}
```

Variance conversion for lognormal variability:

```math
\omega^2 =
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
```

| Parameter | Implied IIV (CV%) | Variance (ω²) |
|---|---:|---:|
| CL/F | 18.5 | 0.03365 |
| V2/F | 30.1 | 0.08673 |

The CV values were back-calculated from the supplied ETA variances.

No additional IIV on KA, Q/F, or V3/F is implemented.

### **Variance-Covariance Matrix**

An independent random-effects structure was assumed.

```math
\Omega =
\begin{bmatrix}
0.03365 & 0 \\
0 & 0.08673
\end{bmatrix}
```

## **Residual Unexplained Variability (RUV)**

A combined proportional and additive residual error model was provisionally implemented.

```math
C_{obs,ij} =
C_{pred,ij}(1+\epsilon_{PROP,ij})
+\epsilon_{ADD,ij}
```

| Parameter | Assumed Variance (σ²) | Calculated SD | SD Unit |
|---|---:|---:|---|
| Proportional error | 0.0820 | 0.28636 | — |
| Additive error | 0.0100 | 0.10 | ng/mL |

Proportional residual error:

```math
\epsilon_{PROP} \sim N(0,0.0820)
```

```math
SD_{PROP} =
\sqrt{0.0820}
= 0.28636
```

Additive residual error:

```math
\epsilon_{ADD} \sim N(0,0.0100)
```

```math
SD_{ADD} =
\sqrt{0.0100}
= 0.10
```

The supplied SIGMA values are provisionally interpreted as variances on the ng/mL concentration scale.

## **Model Reconstruction and Simulation**

The Dudkowski PK model was reconstructed in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations of concentration-time profiles and derivation of systemic alogliptin exposure.

The original publication described the pharmacokinetics and pharmacodynamics of alogliptin in pediatric and adult patients with T2DM. The model included separate estimates of KA and CL/F for the two populations, with body weight incorporated through allometric scaling.

The reconstructed PK model can be used to derive exposure metrics, including:

- AUC
- Cmax
- Tmax
- Cmin

Individual model-predicted concentrations (IPRED), rather than concentrations containing residual error (DV), should be used for exposure calculations.

## **NONMEM Code**

```text
$PROBLEM DUDKOWSKI ALOGLIPTIN POPPK MODEL 2017

$INPUT ID TIME AMT DV EVID MDV CMT RATE WT ADULT

$DATA alogliptin_dudkowski_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

KAPED   = THETA(1)
KAADULT = THETA(2)
CLPED   = THETA(3)
CLADULT = THETA(4)
TVV2    = THETA(5)
TVV3    = THETA(6)
TVQ     = THETA(7)

REFWT = 70

KA   = KAPED
TVCL = CLPED

IF (ADULT.EQ.1) THEN
  KA   = KAADULT
  TVCL = CLADULT
ENDIF

CL = TVCL*(WT/REFWT)**0.75*EXP(ETA(1))

V2 = TVV2*(WT/REFWT)*EXP(ETA(2))

; Provisional allometric scaling

V3 = TVV3*(WT/REFWT)

Q = TVQ*(WT/REFWT)**0.75

; Plasma concentration in ng/mL

S2 = V2/1000

$ERROR

IPRED = F

Y = IPRED*(1+EPS(1))+EPS(2)

$THETA
(0,0.590) ; Pediatric KA (1/h)
(0,1.66)  ; Adult KA (1/h)
(0,14.4)  ; Pediatric CL/F (L/h)
(0,13.0)  ; Adult CL/F (L/h)
(0,125)   ; V2/F (L)
(0,117)   ; V3/F (L)
(0,11.7)  ; Q/F (L/h)

$OMEGA
0.03365   ; ETA_CL
0.08673   ; ETA_V2

$SIGMA
0.0820    ; Proportional error variance
0.0100    ; Additive error variance (provisional ng/mL scale)

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED WT ADULT KA CL V2 V3 Q
NOPRINT ONEHEADER NOAPPEND
FILE=alogliptin_dudkowski_tab.csv
```

The NONMEM control stream is configured for simulation using the supplied population parameter estimates. Oral dose administration is assigned to CMT = 1, and central concentration observations to CMT = 2.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

alogliptin_pk <- '
$PROB
- Dudkowski et al. (2017): Alogliptin population PK
- Adult and pediatric patients with T2DM

$PARAM @annotated
KA_PED   : 0.590 : Pediatric absorption rate constant (1/h)
KA_ADULT : 1.66  : Adult absorption rate constant (1/h)

CL_PED   : 14.4  : Pediatric apparent clearance (L/h)
CL_ADULT : 13.0  : Adult apparent clearance (L/h)

V2       : 125   : Apparent central volume (L)
V3       : 117   : Apparent peripheral volume (L)
Q        : 11.7  : Apparent intercompartmental clearance (L/h)

WT       : 70    : Body weight (kg)
REF_WT   : 70    : Reference body weight (kg)

POW_CL   : 0.75  : Weight exponent on CL/F
POW_V    : 1.0   : Weight exponent on volume
POW_Q    : 0.75  : Provisional weight exponent on Q/F

ADULT    : 0     : 0 = pediatric, 1 = adult

$CMT @annotated
GUT      : Dosing/absorption compartment (mg)
CENT     : Central compartment (mg)
PERIPH   : Peripheral compartment (mg)

$OMEGA @labels ETA_CL ETA_V2
0.03365
0.08673

$SIGMA @labels PROP_PK ADD_PK
0.0820
0.0100

$MAIN

double TVCL = CL_PED;
double KAi  = KA_PED;

if (ADULT == 1) {
  TVCL = CL_ADULT;
  KAi  = KA_ADULT;
}

double CLi = TVCL *
             pow(WT/REF_WT, POW_CL) *
             exp(ETA_CL);

double V2i = V2 *
             pow(WT/REF_WT, POW_V) *
             exp(ETA_V2);

// Provisional allometric scaling

double V3i = V3 *
             pow(WT/REF_WT, POW_V);

double Qi = Q *
            pow(WT/REF_WT, POW_Q);

$ODE

dxdt_GUT = -KAi * GUT;

dxdt_CENT = KAi * GUT
            - (CLi/V2i) * CENT
            - (Qi/V2i) * CENT
            + (Qi/V3i) * PERIPH;

dxdt_PERIPH = (Qi/V2i) * CENT
              - (Qi/V3i) * PERIPH;

$TABLE

capture CP_ngmL = 1000.0 * CENT/V2i;

capture IPRED = CP_ngmL;

capture DV_PK = IPRED * (1.0 + EPS(1)) + EPS(2);

$CAPTURE
KAi CLi V2i V3i Qi TVCL
CL_PED CL_ADULT KA_PED KA_ADULT
WT REF_WT ADULT
'

mod_alog <- mcode("alogliptin_dudkowski_pk", alogliptin_pk)
```

## **Note**

- The original model was developed from a relatively small phase I study involving 24 pediatric and 22 adult patients with T2DM.
- The pediatric population consisted of patients aged 10–17 years with relatively high body weights. Extrapolation to younger children or populations with substantially different body weights has not been established.
- Patients with renal impairment were excluded from the original study. Although renal function is an important determinant of alogliptin exposure, no renal function covariate is included in this reconstructed model.
- The original study collected single-dose PK data. Multiple-dose and steady-state exposures were evaluated through model-based simulations.
- This reconstruction describes only the PK portion of the original PK/PD model. The pharmacodynamic model describing DPP-4 inhibition is not included.
- The numerical parameter estimates, compartment-specific allometric scaling, covariance structure, and residual error parameterization require verification against Supplemental Table 1. In particular, if the additive residual error variance was originally expressed in (mg/L)², conversion to (ng/mL)² is required.
- The reconstructed model has not yet been independently validated against the original publication's simulation outputs and is intended for research purposes.

[Supplemental Table 1](https://static-content.springer.com/esm/art%3A10.1007%2Fs00228-016-2175-1/MediaObjects/228_2016_2175_MOESM4_ESM.docx)

Updated 12/14/2026, by Merilyn.
