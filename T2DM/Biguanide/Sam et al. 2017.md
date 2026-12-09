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

Continuous variables are presented as median (range).

The demographic characteristics describe the 30 subjects with PK samples, of whom 28 were included in the final population PK analysis.

## **Structural Model**

- One-compartment model with first-order elimination.
- Two parallel absorption compartments with distinct first-order absorption rate constants.
- A lag time was incorporated into the second absorption pathway.
- Body weight was incorporated through allometric scaling of CL/F and V/F.
- Estimated glomerular filtration rate (eGFR) was included as a covariate on CL/F.
- Correlated interindividual variability was included for CL/F and V/F.

The parallel absorption structure was selected to describe the double peaks observed in 20 of the 28 individual concentration-time profiles.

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

First absorption compartment:

```math
\frac{dA_{GUT1}}{dt}
=
-K_{a1}A_{GUT1}
```

Second absorption compartment:

```math
\frac{dA_{GUT2}}{dt}
=
-K_{a2}A_{GUT2}
```

Central compartment:

```math
\frac{dA_{CENT}}{dt}
=
K_{a1}A_{GUT1}
+
K_{a2}A_{GUT2}
-
\frac{CL/F}{V/F}A_{CENT}
```

Plasma concentration:

```math
C_p =
\frac{1000 \times A_{CENT}}{V/F}
```

Metformin amounts are expressed in mg, time in hours, and plasma concentrations in ng/mL.

### **Dose Fraction and Delayed Absorption**

At each oral dose administration:

```math
A_{GUT1}(t^+)
=
A_{GUT1}(t^-)+f \times Dose
```

The remaining fraction enters the second absorption compartment after the absorption lag time:

```math
A_{GUT2}((t+t_x)^+)
=
A_{GUT2}((t+t_x)^-)
+
(1-f)\times Dose
```

The fraction entering the first absorption compartment is:

```math
f=0.446
```

The fraction entering the second absorption compartment is:

```math
1-f=0.554
```

The second absorption pathway begins 2.28 hours after dose administration.

Because the model is parameterized in terms of apparent clearance and apparent volume of distribution, absolute bioavailability is not separately applied in this model reconstruction.

## **Population PK Parameters**

The population PK parameters were reconstructed from Table 3 of Sam et al. (2017).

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

*The reference eGFR of 116 was adopted from the reported population median. The exact reference eGFR used in the final NONMEM control stream was not explicitly specified.

### **Bootstrap Results**

| Parameter | Bootstrap Median | 95% CI |
|---|---:|---|
| KA1 | 0.292 | 0.124–0.689 |
| KA2 | 0.141 | 0.00139–47.8 |
| CL/F | 68.3 | 59.6–79.3 |
| V/F | 29.2 | 1.00–61.9 |
| TX | 2.20 | 0.0318–2.85 |
| FRAC | 0.468 | 0.280–0.985 |
| POW_EGFR | 1.08 | 0.008–1.84 |

The bootstrap analysis was performed using 1,000 resampled datasets.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Body weight (WT) | CL/F | Allometric |
| Body weight (WT) | V/F | Linear scaling |
| eGFR | CL/F | Power function |

### **Individual Clearance**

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

### **Individual Volume of Distribution**

```math
(V/F)_i =
28.8
\times
\left(\frac{WT_i}{77.6}\right)
\times
e^{\eta_V}
```

### **Individual Absorption Rate Constants**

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

### **Covariate Selection**

| Covariate | Associated Parameter | ΔMOFV | P-value | Retained |
|---|---|---:|---|---|
| Glucose | V/F | -4.674 | <0.05 | No |
| eGFR | CL/F | -6.658 | <0.01 | Yes |
| Left arm fat | KA1 | -6.587 | <0.01 | No |

Among the additional covariates investigated, eGFR was retained in the final multivariate model (P <0.001).

SLC22A1 genetic polymorphisms were investigated but were not identified as significant covariates on metformin PK parameters.

## **Estimated Glomerular Filtration Rate**

Renal function was estimated using the revised Schwartz equation.

```math
eGFR =
0.413 \times
\frac{HT}{SCr}
```

Where:

- HT: Height in cm.
- SCr: Serum creatinine in mg/dL.
- eGFR: Estimated glomerular filtration rate in mL/min/1.73 m².

The indexed eGFR is used directly in the reconstructed covariate equation.

## **Interindividual Variability (IIV)**

Interindividual variability was described using exponential random effects.

```math
P_i =
P_{TV}\times e^{\eta_i}
```

```math
\eta \sim N(0,\Omega)
```

The original publication reported IIV directly as variances (ω²). Therefore, the reported values were directly implemented without further conversion from CV%.

| Parameter | Reported CV (%) | Variance (ω²) | ETA SD | RSE (%) |
|---|---:|---:|---:|---:|
| V/F | 63.7 | 0.406 | 0.637 | 37.7 |
| CL/F | 28.4 | 0.0804 | 0.284 | 38.3 |
| KA1 | 32.1 | 0.103 | 0.321 | 38.3 |
| KA2 | 56.9 | 0.324 | 0.569 | 39.2 |

The CV values reported in the publication are consistent with the approximation:

```math
CV(\%)=100\sqrt{\omega^2}
```

The reported variances were retained rather than recalculated using an alternative CV-to-variance conversion.

### **Covariance between CL/F and V/F**

The covariance between the random effects of CL/F and V/F was reported as 0.129.

```math
\mathrm{Cov}(\eta_V,\eta_{CL})=0.129
```

The corresponding correlation coefficient was calculated as:

```math
\rho_{V,CL}
=
\frac{
\mathrm{Cov}(\eta_V,\eta_{CL})
}{
\sqrt{\omega_V^2}
\sqrt{\omega_{CL}^2}
}
```

```math
\rho_{V,CL}
=
\frac{0.129}{
\sqrt{0.406}\times\sqrt{0.0804}
}
\approx 0.714
```

| Random Effects | Covariance | Calculated Correlation |
|---|---:|---:|
| ETA_V and ETA_CL | 0.129 | 0.714 |

### **Variance-Covariance Matrix**

Random effect order: ETA_V, ETA_CL, ETA_KA1, ETA_KA2.

```math
\Omega =
\begin{bmatrix}
0.406 & 0.129 & 0 & 0 \\
0.129 & 0.0804 & 0 & 0 \\
0 & 0 & 0.103 & 0 \\
0 & 0 & 0 & 0.324
\end{bmatrix}
```

The covariance reported in the final parameter table was retained.

No additional correlations were reported for the absorption rate constants.

## **Interoccasion Variability (IOV)**

No interoccasion variability was reported in the final model.

## **Residual Unexplained Variability (RUV)**

The original publication described an additive residual error model applied to natural log-transformed metformin concentrations.

However, Table 3 reported the residual standard deviation in mg/L.

| Parameter | Estimate | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| Residual error SD | 1.58 | 16.9 | 1.14 (1.09–1.24) |

### **Interpretation 1: Additive Error on the Original Concentration Scale**

If the reported residual standard deviation represents an additive error of 1.58 mg/L:

```math
C_{obs}
=
C_{pred}+\epsilon_{ADD}
```

```math
\sigma^2_{ADD}
=
1.58^2
=
2.4964
```

For concentrations expressed in ng/mL:

```math
SD_{ADD}
=
1.58 \times 1000
=
1580 \ \mathrm{ng/mL}
```

```math
\sigma^2_{ADD}
=
1580^2
=
2496400
```

### **Interpretation 2: Additive Error on the Logarithmic Scale**

If the residual standard deviation of 1.58 refers to the log-transformed concentration scale:

```math
\ln(C_{obs})
=
\ln(C_{pred})+\epsilon
```

```math
\epsilon \sim N(0,2.4964)
```

Back-transformation gives:

```math
C_{obs}
=
C_{pred}\times e^\epsilon
```

These two error models are not equivalent.

The reconstructed model provides both interpretations as optional simulation settings. Residual error is disabled by default until the original error model can be confirmed.

| ERRMODE | Residual Error Model |
|---|---|
| 0 | No residual error |
| 1 | Additive error on original concentration scale |
| 2 | Additive error on logarithmic concentration scale |

## **Model Reconstruction and Simulation**

The Sam PopPK model was reconstructed from the reported structural parameters, covariate relationships, and variance-covariance matrix using NONMEM and R with the mrgsolve package.

The model supports:

- Single-dose concentration-time simulations.
- Multiple-dose concentration-time simulations.
- Steady-state concentration-time simulations.
- Parallel absorption with delayed secondary absorption.
- Simulation of interindividual variability.
- Evaluation of body weight and eGFR as PK covariates.
- Derivation of systemic metformin exposure.

The original model used NONMEM ADVAN5 TRANS1. The reconstructed NONMEM model uses ADVAN13 to implement the equivalent differential equations.

## **NONMEM Code**

```nonmem
$PROBLEM SAM METFORMIN PEDIATRIC POPPK MODEL 2017

; One-compartment model with two parallel absorption pathways
; Delayed input into second absorption compartment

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

; Dose fraction allocated to each absorption compartment

F1 = FRAC
F2 = 1-FRAC

; Delayed second absorption pathway

ALAG2 = TX

; Central concentration in ng/mL

S3 = V/1000

; Residual error setting
; 0 = No residual error
; 1 = Additive original concentration scale
; 2 = Additive logarithmic concentration scale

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
1.10          ; eGFR exponent on CL/F

$OMEGA BLOCK(2)

0.406
0.129 0.0804

; ETA(1) = V/F
; ETA(2) = CL/F

$OMEGA

0.103     ; ETA(3): KA1
0.324     ; ETA(4): KA2

$SIGMA

1 FIX     ; Standardized residual random effect

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED WT EGFR KA1 KA2 CL V FRAC TX
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_sam_tab.csv
```

### **NONMEM Dosing Dataset**

Each oral dose must be represented by two dosing records at the same nominal administration time.

The full nominal dose is entered in both dosing records because the dose fractions are applied internally using F1 and F2.

Example:

```csv
ID,TIME,AMT,DV,EVID,MDV,CMT,RATE,WT,EGFR
1,0,1000,0,1,1,1,0,77.6,116
1,0,1000,0,1,1,2,0,77.6,116
1,0.25,0,0,0,0,3,0,77.6,116
1,0.5,0,0,0,0,3,0,77.6,116
1,1,0,0,0,0,3,0,77.6,116
1,2,0,0,0,0,3,0,77.6,116
1,4,0,0,0,0,3,0,77.6,116
1,8,0,0,0,0,3,0,77.6,116
1,12,0,0,0,0,3,0,77.6,116
```

Although two nominal dosing records are entered, their effective doses sum to one administered dose.

The dose should not be manually fractionated in the dataset when F1 and F2 are applied within the model.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Sam et al. 2017 metformin
- Pediatric population PK model
- One-compartment with two parallel absorption pathways

$PARAM @annotated

KA1      : 0.335 : First absorption rate constant (1/h)
KA2      : 0.139 : Second absorption rate constant (1/h)

CL       : 68.1  : Apparent clearance (L/h)
V        : 28.8  : Apparent volume of distribution (L)

FRAC     : 0.446 : Fraction entering first absorption pathway
TX       : 2.28  : Lag time for second absorption pathway (h)

WT       : 77.6  : Body weight (kg)
EGFR     : 116   : Estimated GFR (mL/min/1.73 m2)

REF_WT   : 77.6  : Reference body weight (kg)
REF_EGFR : 116   : Provisional reference eGFR

POW_WT_CL : 0.75 : Body weight exponent on CL/F
POW_WT_V  : 1    : Body weight exponent on V/F
POW_EGFR  : 1.10 : eGFR exponent on CL/F

ERRMODE  : 0     : Residual error model selection
RUV_SD   : 1.58  : Reported residual error standard deviation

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

// Relative dose fractions

F_GUT1 = FRAC;
F_GUT2 = 1.0 - FRAC;

// Lag time for secondary absorption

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














- The study population had relatively preserved renal function, with eGFR ranging from 93 to 180 mL/min/1.73 m². Extrapolation to patients with renal impairment requires caution.
- The two parallel absorption pathways provide flexibility for describing double-peak concentration-time profiles but may not represent anatomically distinct absorption sites.
- The second absorption rate constant (KA2) had a particularly wide bootstrap confidence interval (0.00139–47.8 h⁻¹), suggesting limited parameter robustness or identifiability.
- The apparent volume of distribution also had a wide bootstrap confidence interval.
- The model was developed primarily using steady-state PK data from a noncommercial immediate-release formulation. Its applicability to other formulations and single-dose conditions requires further evaluation.
- The reference eGFR of 116 mL/min/1.73 m² was inferred from the reported population median.
- The parameter labeled F in Table 3 was interpreted as the absorption fraction f, as defined in the structural model and table footnote, rather than absolute oral bioavailability.
- The Methods section describes additive residual variability on log-transformed concentrations, whereas Table 3 reports the residual standard deviation in mg/L. The original residual error implementation requires clarification.
- The structural model and random-effects covariance matrix are reconstructable, but the complete statistical reproduction remains provisional.

Updated 12/09/2026, by Merilyn.

