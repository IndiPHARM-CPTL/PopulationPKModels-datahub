# **Metformin – Sam et al. (2017)**

**Drug class:** Biguanide

**Model type:** PopPK model

**Patient population:** Pediatric patients with severe obesity and insulin resistance (n = 28)

**Model implementation:** R (mrgsolve), NONMEM

**Formulation:** IR metformin

## **Original Publication**

```
Sam WJ, Roza O, Hon YY, Alfaro RM, Calis KA, Reynolds JC, Yanovski JA.
Effects of SLC22A1 polymorphisms on metformin-induced reductions in adiposity and metformin pharmacokinetics in obese children with insulin resistance.
J Clin Pharmacol. 2017;57(2):219–229. DOI: [10.1002/jcph.796](https://doi.org/10.1002/jcph.796)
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

| Baseline Characteristics | Value |
|---|---|
| Patient population | Children with obesity and insulin resistance |
| Subjects with PK samples | 30 |
| Subjects included in PopPK analysis | 28 |
| Plasma concentration observations | 328 |
| Age (years) | 11.2 (7.7–13.5) |
| Body weight (kg) | 77.0 (50.5–118) |
| BMI (kg/m²) | 33.5 (24.2–43.6) |
| eGFR (mL/min/1.73 m²) | 116 (93–180) |
| Fasting insulin (µU/mL) | 23.2 (15.0–71.3) |
| White | 17 |
| African American | 12 |
| Asian | 1 |
| Study duration | 6 months |
| PK sampling | Steady state |
| Predominant study regimen | 1,000 mg twice daily |
| Formulation | Noncommercial immediate-release metformin |

## **Structural Model**

- One-compartment model with two parallel first-order absorption paths and first-order elimination.

## **Model Structure**

```mermaid
flowchart TD
    DOSE[Oral dose] -->|f × Dose| GUT1[Absorption site 1]
    DOSE -->|Delayed input: 1-f| GUT2[Absorption site 2]

    GUT1 -->|Ka1| CENT[Central compartment]
    GUT2 -->|Ka2| CENT

    CENT -->|CL/V| ELIM[Elimination]

    WT[Body weight] -.->|V/F| CENT
    WT -.->|CL/F| ELIM
    EGFR[eGFR] -.->|CL/F| ELIM
```

## **Model Equations**

```math
\frac{dA_{GUT1}}{dt}
=
-K_{a1}A_{GUT1}
```

```math
\frac{dA_{GUT2}}{dt}
=
-K_{a2}A_{GUT2}
```

```math
\frac{dA_{CENT}}{dt}
=
K_{a1}A_{GUT1}
+
K_{a2}A_{GUT2}
-
\frac{CL/F}{V/F}A_{CENT}
```

```math
C_p =
\frac{1000 \times A_{CENT}}{V/F}
```

### **Dose Fraction and Delayed Absorption**

```math
A_{GUT1}(t^+)
=
A_{GUT1}(t^-)+f \times Dose
```

```math
A_{GUT2}((t+t_x)^+)
=
A_{GUT2}((t+t_x)^-)
+
(1-f)\times Dose
```

```math
f=0.446
```

```math
1-f=0.554
```

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| KA1 | First absorption rate constant | 0.335 | h⁻¹ | 17.1 |
| KA2 | Second absorption rate constant | 0.139 | h⁻¹ | 13.6 |
| CL/F | Apparent clearance | 68.1 | L/h | 5.48 |
| V/F | Apparent volume of distribution | 28.8 | L | 17.5 |
| TX | Lag time for second absorption pathway | 2.28 | h | 3.48 |
| FRAC | Fraction entering first absorption pathway | 0.446 | — | 13.4 |
| POW_EGFR | Effect of eGFR on CL/F | 1.10 | — | 34.5 |
| POW_WT_CL | Body weight exponent on CL/F | 0.75 | — | Fixed |
| POW_WT_V | Body weight exponent on V/F | 1 | — | Fixed |
| REF_WT | Reference body weight | 77.6 | kg | — |
| REF_EGFR | Reference eGFR | 116* | mL/min/1.73 m² | — |

## **Covariates**

| Covariate | PK Parameter | 
|---|---|
| Body weight (WT) | CL/F |
| Body weight (WT) | V/F |
| eGFR | CL/F |

### **Clearance**

```math
(CL/F)_i =
68.1
\times
\left(\frac{WT_i}{77.6}\right)^{0.75}
\times
\left(\frac{eGFR_i}{116}\right)^{1.10}
\times
e^{\eta_{CL}}
```

### **Volume of Distribution**

```math
(V/F)_i =
28.8
\times
\left(\frac{WT_i}{77.6}\right)
\times
e^{\eta_V}
```

### **Absorption Rate Constants**

```math
K_{a1,i}
=
0.335 \times e^{\eta_{KA1}}
```

```math
K_{a2,i}
=
0.139 \times e^{\eta_{KA2}}
```

## **IIV**

```math
P_i =
P_{TV}\times e^{\eta_i}
```

```math
\eta \sim N(0,\Omega)
```

| Parameter | Reported CV (%) | Variance (ω²) | ETA SD | RSE (%) |
|---|---:|---:|---:|---:|
| V/F | 63.7 | 0.41 | 0.64 | 37.7 |
| CL/F | 28.4 | 0.081 | 0.29 | 38.3 |
| KA1 | 32.1 | 0.10 | 0.32 | 38.3 |
| KA2 | 56.9 | 0.32 | 0.57 | 39.2 |

```math
CV(\%)=100\sqrt{\omega^2}
```

### **Covariance between CL/F and V/F**

```math
\mathrm{Cov}(\eta_V,\eta_{CL})=0.129
```

| Random Effects | Covariance | 
|---|---:|
| ETA_V and ETA_CL | 0.129 |

### **Variance-Covariance Matrix**

```math
\Omega =
\begin{bmatrix}
0.406 & 0.129 & 0 & 0 \\
0.129 & 0.0804 & 0 & 0 \\
0 & 0 & 0.103 & 0 \\
0 & 0 & 0 & 0.324
\end{bmatrix}
```

## **IOV**

None.

## **RUV**

| Parameter | Estimate | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| Residual error SD | 1.58 | 16.9 | 1.14 (1.09–1.24) |

### **Interpretation: Additive Error on the Logarithmic Scale**
In the article of Sam et al., the authors stated that plasma concentrations of metformin were natural log-transformed before the analysis. The intersubject variability in the PK parameters was modeled assuming an exponential model. Residual variability was modeled using an additive model.

```math
\ln(C_{obs})
=
\ln(C_{pred})+\epsilon
```

```math
\epsilon \sim N(0,2.4964)
```

```math
C_{obs}
=
C_{pred}\times e^\epsilon
```


## **NONMEM Code**

```
$PROBLEM SAM METFORMIN PEDIATRIC POPPK MODEL 2017

$INPUT ID TIME AMT DV EVID MDV CMT RATE WT EGFR

$DATA metformin_sam_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN13 TOL=9

$MODEL
COMP=(GUT1,DEFDOSE)
COMP=(GUT2)
COMP=(CENT,DEFOBS)

$PK

TVKA1 = THETA(1)
TVKA2 = THETA(2)
TVCL  = THETA(3)
TVV   = THETA(4)
TX    = THETA(5)
FRAC  = THETA(6)
POWEGFR = THETA(7)
REFWT   = 77.6
REFEGFR = 116

KA1 = TVKA1*EXP(ETA(3))
KA2 = TVKA2*EXP(ETA(4))

CL = TVCL*(WT/REFWT)**0.75
CL = CL*(EGFR/REFEGFR)**POWEGFR
CL = CL*EXP(ETA(2))

V = TVV*(WT/REFWT)*EXP(ETA(1))

F1 = FRAC
F2 = 1-FRAC

ALAG2 = TX

S3 = V/1000

ERRMODE = 0
RUVSD = 1.58

$DES
DADT(1) = -KA1*A(1)
DADT(2) = -KA2*A(2)
DADT(3) = KA1*A(1)
DADT(3) = DADT(3)+KA2*A(2)
DADT(3) = DADT(3)-(CL/V)*A(3)

$ERROR
IPRED = F
Y = IPRED
IF (ERRMODE.EQ.1) THEN
    Y = IPRED+1000*RUVSD*EPS(1)
ENDIF
IF (ERRMODE.EQ.2) THEN
    Y = IPRED*EXP(RUVSD*EPS(1))
ENDIF

$THETA
(0,0.335)      ; KA1 (1/h)
(0,0.139)      ; KA2 (1/h)
(0,68.1)       ; CL/F (L/h)
(0,28.8)       ; V/F (L)
(0,2.28)       ; TX (h)
(0,0.446,1)    ; Fraction entering GUT1
1.10           ; eGFR exponent on CL/F

$OMEGA BLOCK(2)
0.406
0.129 0.0804


$OMEGA
0.103     ; ETA(3): KA1
0.324     ; ETA(4): KA2

$SIGMA
1 FIX     ; Standardized residual random effect

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED WT EGFR KA1 KA2 CL V FRAC TX
NOPRINT ONEHEADER NOAPPEND NOTITLE FORMAT=,1PE12.5
FILE=metformin_sam_tab.csv
```


## **R Code**

```
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Sam et al., pediatric metformin

$PARAM @annotated
KA1      : 0.335 : Absorption rate constant 1 (1/h)
KA2      : 0.139 : Absorption rate constant 2 (1/h)
CL       : 68.1  : Apparent clearance (L/h)
V        : 28.8  : Apparent volume of distribution (L)
FRAC     : 0.446 : Fraction - first absorption pathway
TX       : 2.28  : Lag time for second absorption (h)
WT       : 77.6  : Body weight (kg)
EGFR     : 116   : Estimated GFR (mL/min/1.73 m2)
REF_WT   : 77.6  : Reference body weight (kg)
REF_EGFR : 116   : Provisional reference eGFR

POW_WT_CL : 0.75 : Body weight exponent on CL/F
POW_WT_V  : 1    : Body weight exponent on V/F
POW_EGFR  : 1.10 : eGFR exponent on CL/F

ERRMODE  : 0     : Residual error model selection
RUV_SD   : 1.58  : Residual error standard deviation

$CMT @annotated

GUT1 : First absorption compartment (mg)
GUT2 : Second absorption compartment (mg)
CENT : Central compartment (mg)

$OMEGA @block @labels ETA_V ETA_CL
0.406
0.129 0.0804

$OMEGA @labels ETA_KA1 ETA_KA2
0.103
0.324

$SIGMA @labels EPS_RUV
1

$MAIN
double KA1i = KA1 * exp(ETA_KA1);
double KA2i = KA2 * exp(ETA_KA2);

double CLi = CL *
             pow(WT/REF_WT, POW_WT_CL) *
             pow(EGFR/REF_EGFR, POW_EGFR) *
             exp(ETA_CL);

double Vi = V *
            pow(WT/REF_WT, POW_WT_V) *
            exp(ETA_V);

F_GUT1 = FRAC;
F_GUT2 = 1.0 - FRAC;
ALAG_GUT2 = TX;

$ODE
dxdt_GUT1 = -KA1i * GUT1;
dxdt_GUT2 = -KA2i * GUT2;
dxdt_CENT = KA1i * GUT1
            + KA2i * GUT2
            - (CLi/Vi) * CENT;

$TABLE
capture CP_ngmL = 1000.0 * CENT/Vi;
capture IPRED = CP_ngmL;
capture DV = IPRED;
if(ERRMODE == 1) {
  DV = IPRED + 1000.0 * RUV_SD * EPS_RUV;
}
if(ERRMODE == 2) {
  DV = IPRED * exp(RUV_SD * EPS_RUV);
}

$CAPTURE
KA1i KA2i CLi Vi CP_ngmL IPRED DV

'
mod <- mcode("metformin_sam_pk", metformin_pk)
```

## **Note**
- Small pediatric population (n = 28) with severe obesity and insulin resistance. The study samples may have been stored over 9 years under -80°C until analysis.
- This is the only metformin model with parallel absorption, which describes double-peak concentration-time profiles. 
- Ka2 has a wide bootstrap CI (0.00139 - 47.8), as well as Vd. 

Updated 12/09/2026, by Merilyn.

