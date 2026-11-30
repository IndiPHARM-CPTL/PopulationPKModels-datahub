# **Metformin – Bardin et al. (2012)**

**Drug class:** Biguanide

**Model type:** PopPK model

**Patient population:** T2DM with and without obesity (n = 105)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Bardin C, Nobecourt E, Larger E, Chast F, Treluyer JM, Urien S.
Population pharmacokinetics of metformin in obese and non-obese 
patients with type 2 diabetes mellitus. 
Eur J Clin Pharmacol. 2012;68(6):961–968.
DOI: [10.1007/s00228-011-1207-0](https://doi.org/10.1007/s00228-011-1207-0)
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

| Baseline Characteristics | Value [mean (range)] |
|---|---|
| Patient population | Patients with T2DM with and without obesity |
| Sample size | 105 (66 males, 39 females) |
| Age (years) | 62.3 (34–87) |
| Body weight (kg) | 89.2 (49–149) |
| Lean body weight (kg) | 57.0 (31.8–86.5) |
| BMI (kg/m²) | 31.87 (20.5–51) |
| Serum creatinine (µmol/L) | 89 (44–184) |
| CrCL (mL/min) | 102.8 (32.5–226.8) |

## **Structural Model**

- One-compartment model: first-order absorption and elimination.

## **Model Equations**

$$
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
$$

$$
\frac{dA_{CENT}}{dt} =
K_a A_{GUT} - \frac{CL}{V}A_{CENT}
$$

$$
C_p = \frac{1000 \times A_{CENT}}{V}
$$

At each oral dose administration:

$$
A_{GUT}(t^+) = A_{GUT}(t^-) + Dose \times F_{REL}
$$

The administered dose is expressed as metformin base (mg), and plasma metformin concentrations are expressed in ng/mL.

## **Population PK Parameters**

The final population PK parameters were reconstructed from Table 3 of Bardin et al. (2012).

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| KA | Absorption rate constant | 0.51 | h⁻¹ | 36 |
| CL/F | Clearance | 55.8 | L/h | 6 |
| V/F | Volume of distribution | 558 | L | 22 |
| POW_CL | LBW on CL/F | 0.75 | — | Fixed |
| POW_V | LBW on V/F | 1 | — | Fixed |
| POW_AGE | Age on CL/F | -1.17 | — | 14 |
| POW_SCR | Serum creatinine on CL/F | -0.28 | — | 29 |
| POW_F | Dose on FREL | 0.23 | — | 49 |
| REF_LBW | Reference lean body weight | 60 | kg | — |
| REF_AGE | Reference age | 60 | years | — |
| REF_SCR | Reference serum creatinine | 90 | µmol/L | — |
| REF_DOSE | Reference metformin base dose | 780 | mg | — |
| FREL | Relative bioavailability at reference dose | 1 | — | Fixed |

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Lean body weight (LBW) | CL/F | Allometric |
| Lean body weight (LBW) | V/F | Linear |
| Age | CL/F | Power |
| Serum creatinine (SCr) | CL/F | Power |
| Dose | FREL | Power |

Individual clearance calculation:

$$
(CL/F)_i = 55.8
\times \left(\frac{LBW_i}{60}\right)^{0.75}
\times \left(\frac{AGE_i}{60}\right)^{-1.17}
\times \left(\frac{SCr_i}{90}\right)^{-0.28}
\times e^{\eta_{CL}}
$$

Individual apparent volume of distribution calculation:

$$
(V/F)_i = 558
\times \left(\frac{LBW_i}{60}\right)
\times e^{\eta_V}
$$

Dose-dependent relative bioavailability:

$$
F_{REL} =
\left(\frac{Dose}{780}\right)^{-0.23}
$$

## **Lean Body Weight (LBW)**

Lean body weight was calculated using the Janmahasatian equation.

Body mass index:

$$
BMI = \frac{BW}{HT^2}
$$

For males:

$$
LBW = \frac{9270 \times BW}{6680 + 216 \times BMI}
$$

For females:

$$
LBW = \frac{9270 \times BW}{8780 + 244 \times BMI}
$$

BW is body weight in kg and HT is height in meters.

## **Interindividual Variability (IIV)**

IIV was implemented using exponential random effects. 

$$
\omega^2 = SD^2
$$

| Parameter | ETA SD | Variance (ω²) | RSE (%) | Shrinkage (%) |
|---|---:|---:|---:|---:|
| CL/F | 0.39 | 0.1521 | 4 | 19 |
| V/F | 0.71 | 0.5041 | 5 | 14 |

The final parameter table did not provide an IIV estimate for KA. Therefore, IIV on KA was not implemented.

### **Correlation between CL/F and V/F**

The correlation coefficient between ETA_CL and ETA_V was reported as 0.88.

$$
\rho_{CL,V} = 0.88
$$

Covariance calculation:

$$
Cov(\eta_{CL},\eta_V)
= 0.88 \times 0.39 \times 0.71
= 0.243672
$$

Variance-covariance matrix:

$$
\Omega =
\begin{bmatrix}
0.1521 & 0.243672 \\
0.243672 & 0.5041
\end{bmatrix}
$$

## **Residual Unexplained Variability (RUV)**

An additive residual error model was implemented.

| Parameter | Estimate | Unit | RSE (%) |
|---|---:|---|---:|
| Additive error (SD) | 0.21 | mg/L | 12 |
| Additive error (SD) | 210 | ng/mL | 12 |
| Additive error variance (σ²) | 44100 | (ng/mL)² | — |

$$
C_{obs} = C_{pred} + \epsilon_{ADD}
$$

$$
\epsilon_{ADD} \sim N(0,44100)
$$

## **Model Reconstruction and Simulation**

The Bardin PK model was reconstructed based on the reported population PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations of concentration-time profiles and derivation of systemic metformin exposure.

The model incorporates lean body weight, age, serum creatinine, dose-dependent relative bioavailability, and correlated interindividual variability between CL/F and V/F.

## **NONMEM Code**

```fortran
$PROBLEM BARDIN METFORMIN POPPK MODEL 2012

; Reference: Bardin et al.
; Eur J Clin Pharmacol. 2012;68(6):961-968.
; DOI: 10.1007/s00228-011-1207-0

$INPUT ID TIME AMT DV EVID MDV CMT RATE LBW AGE SCR DOSEB

$DATA metformin_bardin_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN2 TRANS2

$PK
TVKA    = THETA(1)
TVCL    = THETA(2)
TVV     = THETA(3)
POWAGE  = THETA(4)
POWSCR  = THETA(5)
POWF    = THETA(6)

REFLBW  = 60
REFAGE  = 60
REFSCR  = 90
REFDOSE = 780

KA = TVKA

CL = TVCL*(LBW/REFLBW)**0.75
CL = CL*(AGE/REFAGE)**POWAGE
CL = CL*(SCR/REFSCR)**POWSCR
CL = CL*EXP(ETA(1))

V = TVV*(LBW/REFLBW)*EXP(ETA(2))

FREL = (DOSEB/REFDOSE)**POWF

F1 = FREL

; Scale plasma concentration to ng/mL
S2 = V/1000

$ERROR
IPRED = F

Y = IPRED + EPS(1)

IRES = DV-IPRED

$THETA
(0, 0.51)     ; KA (1/h)
(0, 55.8)     ; CL/F (L/h)
(0, 558)      ; V/F (L)
-1.17         ; Age exponent on CL/F
-0.28         ; SCr exponent on CL/F
-0.23         ; Dose exponent on FREL

$OMEGA BLOCK(2)
0.1521
0.243672 0.5041

$SIGMA
44100         ; Additive error variance (ng/mL)^2

$ESTIMATION METHOD=1 INTERACTION MAXEVAL=9999 PRINT=5 NOABORT

$COVARIANCE

$TABLE ID TIME AMT DV EVID MDV CMT IPRED IRES
LBW AGE SCR DOSEB KA CL V FREL
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_bardin_tab.csv
```

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Metformin population PK model
- One-compartment model with first-order absorption
  and first-order elimination
- Reference: Bardin et al.
  Eur J Clin Pharmacol. 2012;68(6):961-968.
- DOI: 10.1007/s00228-011-1207-0

$PARAM @annotated
KA       : 0.51  : Absorption rate constant (1/h)
CL       : 55.8  : Apparent clearance (L/h)
V        : 558   : Apparent volume of distribution (L)

LBW      : 60    : Lean body weight (kg)
AGE      : 60    : Age (years)
SCR      : 90    : Serum creatinine (umol/L)
DOSEB    : 780   : Metformin base dose (mg)

REF_LBW  : 60    : Reference lean body weight (kg)
REF_AGE  : 60    : Reference age (years)
REF_SCR  : 90    : Reference serum creatinine (umol/L)
REF_DOSE : 780   : Reference metformin base dose (mg)

POW_CL   : 0.75  : LBW exponent on CL/F
POW_V    : 1     : LBW exponent on V/F
POW_AGE  : -1.17 : Age exponent on CL/F
POW_SCR  : -0.28 : SCr exponent on CL/F
POW_F    : -0.23 : Dose exponent on FREL

$CMT @annotated
GUT  : Dosing/absorption compartment (mg)
CENT : Central compartment (mg)

$OMEGA @block @labels ETA_CL ETA_V
0.1521
0.243672 0.5041

$SIGMA @labels EPS_ADD
44100

$MAIN
double KAi = KA;

double CLi = CL *
             pow(LBW/REF_LBW, POW_CL) *
             pow(AGE/REF_AGE, POW_AGE) *
             pow(SCR/REF_SCR, POW_SCR) *
             exp(ETA_CL);

double Vi = V *
            pow(LBW/REF_LBW, POW_V) *
            exp(ETA_V);

double FREL = pow(DOSEB/REF_DOSE, POW_F);

F_GUT = FREL;

$ODE
dxdt_GUT  = -KAi * GUT;

dxdt_CENT = KAi * GUT - (CLi/Vi) * CENT;

$TABLE
capture CP_ngmL = 1000.0 * CENT/Vi;

capture IPRED = CP_ngmL;

capture DV = IPRED + EPS(1);

$CAPTURE
KAi CLi Vi FREL LBW AGE SCR DOSEB
'

mod <- mcode("metformin_bardin_pk", metformin_pk)
```


## **Note**

The final PopPK model was developed in 105 patients with T2DM across a wide range of body weights and BMI values. Lean body weight was selected as the body-size descriptor for CL/F and V/F. Age and serum creatinine were negatively associated with CL/F.

Dose-dependent relative bioavailability was incorporated into the final model to characterize the nonlinear relationship between administered dose and systemic metformin exposure.

The inclusion of covariates reduced the reported between-subject variability on CL/F from 0.55 to 0.39. The final model had AIC and BIC values of 273 and 299, respectively.

The current reconstruction prioritizes the parameter estimates reported in Table 3. The LBW exponent on V/F and the dose exponent on FREL differ between the narrative equations and the parameter tables of the original publication.

The model includes only the pharmacokinetic component and does not describe pharmacodynamic or exposure-response relationships.


- Replication of published concentration-time profiles: Pending.

Updated 11/30/2026, by Merilyn.
