# **Alogliptin – Dudkowski et al. (2017)**

**Drug class:** DPP-4 inhibitor

**Model type:** PK/PD model

**Patient population:** Pediatric and adult patients with T2DM (n = 46)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Dudkowski C, Tsai M, Liu J, Zhao Z, Schmidt E, Xie J. The pharmacokinetics and pharmacodynamics of alogliptin in children,  adolescents, and adults with type 2 diabetes mellitus. Eur J Clin Pharmacol. 2017;73(3):279–288. DOI: [10.1007/s00228-016-2175-1](https://doi.org/10.1007/s00228-016-2175-1)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026). *PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software]. [GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Baseline Characteristics | Children - Aloglitpin 12.5 mg | Children - Aloglitpin  25 mg | Adolescents - Aloglitpin 12.5 mg | Adolescents - Aloglitpin 25 mg | Adults - Aloglitpin 25 mg |
|---|---:|---:|---:|---:|---:|
| Sample size | 5 | 4 | 8 | 7 | 22 |
| Male | 1 | 1 | 2 | 2 | 6 |
| Female | 4 | 3 | 6 | 5 | 16 |
| Age (years) | 12.4 (0.89) | 12.0 (0.82) | 15.4 (0.92) | 15.1 (0.69) | 51.3 (8.24) |
| Body weight (kg) | 86.62 (13.98) | 98.90 (11.96) | 116.28 (33.16) | 103.71 (17.10) | 92.25 (16.45) |
| BMI (kg/m²) | 33.22 (4.62) | 36.16 (3.42) | 40.92 (9.19) | 36.46 (6.76) | 32.84 (4.49) |
| CrCL | 111.46 (11.53) | 114.84 (30.09) | 124.88 (23.78) | 112.63 (30.75) | 87.69 (21.50) |

- Age category: Children: 10-13 years; Adolescents: 14-18 years; Adults: 18–65 years.

## **Structural Model**

- Two-compartment model: first-order absorption and elimination.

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

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| KA_PED | Ped absorption rate constant | 0.59 | h⁻¹ |
| KA_ADULT | Adult absorption rate constant | 1.66 | h⁻¹ |
| CL_PED | Ped apparent clearance | 14.4 | L/h |
| CL_ADULT | Adult apparent clearance | 13.0 | L/h |
| V2/F | Apparent central volume of distribution | 125 | L |
| V3/F | Apparent peripheral volume of distribution | 117 | L |
| Q/F | Apparent intercompartmental clearance | 11.7 | L/h |
| POW_CL | Body weight exponent on CL/F | 0.75 | — |
| POW_V | Body weight exponent on volume | 1 | — |
| POW_Q | Body weight exponent on Q/F (provisional) | 0.75 | — |
| REF_WT | Reference body weight | 70 | kg |

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Ped/adult classification | KA | Categorical |
| Ped/adult classification | CL/F | Categorical |
| Body weight | CL/F | Allometric |
| Body weight | V2/F, V3/F | Linear |
| Body weight | Q/F | Allometric |

| ADULT | Patient Population | KA (h⁻¹) | CL/F (L/h) |
|---:|---|---:|---:|
| 0 | Pediatric | 0.59 | 14.4 |
| 1 | Adult | 1.66 | 13.0 |

```math
(CL/F)_i =
14.4
\times \left(\frac{WT_i}{70}\right)^{0.75}
\times e^{\eta_{CL}}
```

```math
(CL/F)_i =
13.0
\times \left(\frac{WT_i}{70}\right)^{0.75}
\times e^{\eta_{CL}}
```

```math
(V_2/F)_i =
125
\times \left(\frac{WT_i}{70}\right)
\times e^{\eta_{V2}}
```

```math
(V_3/F)_i =
117
\times \left(\frac{WT_i}{70}\right)
```

```math
(Q/F)_i =
11.7
\times \left(\frac{WT_i}{70}\right)^{0.75}
```

## **IIV**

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

```math
\Omega =
\begin{bmatrix}
0.03365 & 0 \\
0 & 0.08673
\end{bmatrix}
```

## **RUV**

```math
C_{obs,ij} =
C_{pred,ij}(1+\epsilon_{PROP,ij})
+\epsilon_{ADD,ij}
```

| Parameter | Assumed Variance (σ²) | Calculated SD | SD Unit |
|---|---:|---:|---|
| Proportional | 0.082 | 0.28636 | — |
| Additive | 0.010 | 0.10 | ng/mL |

Proportional:

```math
\epsilon_{PROP} \sim N(0,0.0820)
```

```math
SD_{PROP} =
\sqrt{0.0820}
= 0.28636
```

Additive:

```math
\epsilon_{ADD} \sim N(0,0.0100)
```

```math
SD_{ADD} =
\sqrt{0.0100}
= 0.10
```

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

V3 = TVV3*(WT/REFWT)

Q = TVQ*(WT/REFWT)**0.75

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
0.0100    ; Additive error variance 

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED WT ADULT KA CL V2 V3 Q
NOPRINT ONEHEADER NOAPPEND
FILE=alogliptin_dudkowski_tab.csv
```


## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

alogliptin_pk <- '
$PROB
- Dudkowski et al. (2017): Alogliptin population PK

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
0.082
0.010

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
KAi CLi V2i V3i Qi TVCL CL_PED CL_ADULT KA_PED KA_ADULT WT REF_WT ADULT
'

mod_alog <- mcode("alogliptin_dudkowski_pk", alogliptin_pk)
```

## **Note**
- original model was PK/PD - please see below.

## **PK/PD NONMEM Code**

```
$PROBLEM DUDKOWSKI ALOGLIPTIN POPPKPD MODEL 2017

$INPUT ID TIME AMT DV EVID MDV CMT RATE WT ADULT DVID

$DATA pkpdalogliptin_dudkowski_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

KAPED    = THETA(1)
KAADULT  = THETA(2)
CLPED    = THETA(3)
CLADULT  = THETA(4)
TVV2     = THETA(5)
TVV3     = THETA(6)
TVQ      = THETA(7)

EC50PED  = THETA(8)
EC50ADULT = THETA(9)
E0       = THETA(10)
EMAX     = THETA(11)
HILL     = THETA(12)

REFWT = 70

KA     = KAPED
TVCL   = CLPED
TVEC50 = EC50PED

IF (ADULT.EQ.1) THEN
  KA     = KAADULT
  TVCL   = CLADULT
  TVEC50 = EC50ADULT
ENDIF

CL = TVCL*(WT/REFWT)**0.75*EXP(ETA(1))

V2 = TVV2*(WT/REFWT)*EXP(ETA(2))

V3 = TVV3*(WT/REFWT)

Q = TVQ*(WT/REFWT)**0.75

EC50 = TVEC50*EXP(ETA(3))

S2 = V2/1000

$ERROR

CP = F

IF (CP.LT.0) CP = 0

DPP4INH = E0 + EMAX*CP**HILL/
          (EC50**HILL+CP**HILL)

IPRED = CP

Y = IPRED*(1+EPS(1))+EPS(2)

IF (DVID.EQ.2) THEN
  IPRED = DPP4INH
  Y = IPRED+EPS(3)
ENDIF

$THETA

(0,0.590) ; KA pediatric (1/h)
(0,1.66)  ; KA adult (1/h)
(0,14.4)  ; CL/F pediatric (L/h)
(0,13.0)  ; CL/F adult (L/h)
(0,125)   ; V2/F (L)
(0,117)   ; V3/F (L)
(0,11.7)  ; Q/F (L/h)

(0,6.38)  ; EC50 pediatric (ng/mL)
(0,5.45)  ; EC50 adult (ng/mL)
0 FIX     ; Baseline response (%)
(0,99.3)  ; EMAX (%)
(0,0.857) ; Hill coefficient

$OMEGA

0.03365   ; ETA_CL
0.08673   ; ETA_V2
0.05876   ; ETA_EC50

$SIGMA

0.0820       ; PK proportional variance
0.0100 FIX   ; PK additive variance
3.67         ; PD additive variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT DVID IPRED CP DPP4INH WT ADULT KA CL V2 V3 Q EC50 EMAX HILL NOPRINT ONEHEADER NOAPPEND
FILE=pkpdalogliptin_dudkowski_pkpd_tab.csv
```


## **PK/PD R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

alogliptin_pkpd <- '
$PROB
- Dudkowski et al. 2017

$PARAM @annotated
KA_PED   : 0.590 : Pediatric absorption rate constant (1/h)
KA_ADULT : 1.66  : Adult absorption rate constant (1/h)
CL_PED   : 14.4  : Pediatric apparent clearance (L/h)
CL_ADULT : 13.0  : Adult apparent clearance (L/h)
V2       : 125   : Apparent central volume (L)
V3       : 117   : Apparent peripheral volume (L)
Q        : 11.7  : Apparent intercompartmental clearance (L/h)
EC50_PED   : 6.38 : Pediatric EC50 (ng/mL)
EC50_ADULT : 5.45 : Adult EC50 (ng/mL)
E0       : 0     : Baseline DPP-4 inhibition (%)
EMAX     : 99.3  : Maximum DPP-4 inhibition (%)
GAMMA    : 0.857 : Hill coefficient
WT       : 70    : Body weight (kg)
REF_WT   : 70    : Reference body weight (kg)
POW_CL   : 0.75  : Weight exponent on CL/F
POW_V    : 1     : Weight exponent on volume
POW_Q    : 0.75  : Provisional weight exponent on Q/F
ADULT    : 0     : 0 = pediatric, 1 = adult

$CMT @annotated
GUT      : Dosing/absorption compartment (mg)
CENT     : Central compartment (mg)
PERIPH   : Peripheral compartment (mg)

$OMEGA @labels ETA_CL ETA_V2 ETA_EC50
0.034
0.087
0.059

$SIGMA @labels PROP_PK ADD_PK ADD_PD
0.082
0.010
3.67

$MAIN

double TVCL   = CL_PED;
double KAi    = KA_PED;
double TVEC50 = EC50_PED;

if (ADULT == 1) {
  TVCL   = CL_ADULT;
  KAi    = KA_ADULT;
  TVEC50 = EC50_ADULT;
}

double CLi = TVCL *
             pow(WT/REF_WT, POW_CL) *
             exp(ETA_CL);

double V2i = V2 *
             pow(WT/REF_WT, POW_V) *
             exp(ETA_V2);

double V3i = V3 *
             pow(WT/REF_WT, POW_V);

double Qi = Q *
            pow(WT/REF_WT, POW_Q);

double EC50i = TVEC50 *
               exp(ETA_EC50);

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

capture IPRED_PK = CP_ngmL;

capture DV_PK = IPRED_PK * (1.0 + EPS(1)) + EPS(2);

double CP_POS = CP_ngmL;

if (CP_POS < 0.0) {
  CP_POS = 0.0;
}

double CP_HILL = pow(CP_POS, GAMMA);

double EC50_HILL = pow(EC50i, GAMMA);

capture DPP4_INHIB = E0 +
                     EMAX * CP_HILL /
                     (EC50_HILL + CP_HILL);

capture IPRED_PD = DPP4_INHIB;

capture DV_PD = IPRED_PD + EPS(3);

$CAPTURE
KAi CLi V2i V3i Qi EC50i TVCL TVEC50 WT REF_WT ADULT E0 EMAX GAMMA
'
mod_alog <- mcode("alogliptin_dudkowski_pkpd", alogliptin_pkpd)
```






Updated 12/14/2026, by Merilyn.
