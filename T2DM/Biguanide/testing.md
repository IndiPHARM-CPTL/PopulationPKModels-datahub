# **Metformin – Chae et al. (2012)**

**Drug class:** Biguanide

**Model type:** PopPK/PD model (signal transduction model)

**Patient population:** Healthy male volunteers (n = 42)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

Chae JW, Baek IH, Lee BY, Cho SK, Kwon KI.
Population PK/PD analysis of metformin using the signal transduction model.
Br J Clin Pharmacol. 2012;74(5):815–823.

DOI: [10.1111/j.1365-2125.2012.04260.x](https://doi.org/10.1111/j.1365-2125.2012.04260.x)

[Full Text](https://pmc.ncbi.nlm.nih.gov/articles/PMC3495146/)

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026).
*PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software].

[GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)

## **Study Population**

| Baseline Characteristics | Mean (SD) | Median | Range |
|---|---:|---:|---:|
| Sample size | 42 males | — | — |
| Age (years) | 26 (4) | 27 | 21–31 |
| Body weight (kg) | 69 (8) | 69 | 61–78 |
| Height (m) | 1.8 (0.1) | 1.7 | 1.6–1.8 |
| FPG (mg/dL) | 98 (7) | 98 | 92–105 |
| CrCL (mL/min) | 107 (16) | 106 | 90–123 |
| Total bilirubin (mg/dL) | 1.1 (0.3) | 1.1 | 0.8–1.6 |
| Hemoglobin (g/dL) | 16 (0.8) | 16 | 15–17 |

| Study Characteristics | Description |
|---|---|
| Dose | 500 mg |
| Route of administration | Oral |
| Number of PK observations | 504 |
| Number of PD observations | 504 |
| Total observations | 1008 |
| Original modeling software | NONMEM VI |
| Modeling approach | Sequential PK/PD analysis |
| Bootstrap resampling | 1000 |

## **Structural Model**

- PK: One-compartment model; first-order absorption and elimination.
- PD: Three-step signal transduction model with a sigmoidal Emax function.
- Biomarker: Percentage glucose-lowering effect relative to the control condition.
- Covariate: Creatinine clearance (CLCR) on CL/F.

## **Model Equations**

### **Pharmacokinetic Model**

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

The administered dose is expressed in mg, and plasma metformin concentration is expressed in ng/mL.

### **Pharmacodynamic Model**

The systemic metformin concentration drives a sigmoidal Emax function, followed by three sequential signal transduction compartments.

Drug stimulation function:

$$
DR =
\frac{E_{max}C_p^{\gamma}}
{EC_{50}^{\gamma}+C_p^{\gamma}}
$$

Signal transduction compartments:

$$
\frac{dM_1}{dt} =
\frac{DR-M_1}{\tau}
$$

$$
\frac{dM_2}{dt} =
\frac{M_1-M_2}{\tau}
$$

$$
\frac{dM_3}{dt} =
\frac{M_2-M_3}{\tau}
$$

Predicted pharmacodynamic response:

$$
R = M_3
$$

Initial conditions in the absence of metformin:

$$
M_1(0)=M_2(0)=M_3(0)=0
$$

The PD response represents the percentage glucose-lowering effect.

## **Population PK/PD Parameters**

The population PK/PD parameters were reconstructed from Table 2 of Chae et al. (2012).

### **Pharmacokinetic Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| KA | Absorption rate constant | 0.41 | h⁻¹ | 2.43 |
| CL/F | Apparent clearance | 52.6 | L/h | 4.18 |
| V/F | Apparent volume of distribution | 113 | L | 56.6 |
| POW_CLCR | Power coefficient of CLCR on CL/F | 0.782 | — | — |
| REF_CLCR | Reference creatinine clearance | 106.5 | mL/min | — |

### **Pharmacodynamic Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| TAU | Mean transit time per compartment | 0.50 | h | 2.97 |
| EMAX | Maximum stimulation | 19.8 | % | 3.17 |
| EC50 | Half-maximal stimulation concentration | 3680 | ng/mL | 3.89 |
| HILL | Hill coefficient | 0.55 | — | 9.05 |

The reported EC50 of 3.68 µg/mL was converted to 3680 ng/mL for consistency with the plasma concentration units used in the IndiPHARM database.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Creatinine clearance (CLCR) | CL/F | Power |

Individual clearance calculation:

$$
(CL/F)_i =
52.6 \times
\left(\frac{CLCR_i}{106.5}\right)^{0.782}
\times e^{\eta_{CL}}
$$

Individual volume of distribution calculation:

$$
(V/F)_i = 113 \times e^{\eta_V}
$$

Individual Hill coefficient calculation:

$$
\gamma_i = 0.55 \times e^{\eta_{\gamma}}
$$

## **Interindividual Variability (IIV)**

IIV was implemented using exponential random effects.

The reported IIV values were converted from CV (%) to variance (ω²), assuming lognormal parameter distributions.

$$
\omega^2 =
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
$$

| Parameter | IIV (CV%) | Variance (ω²) |
|---|---:|---:|
| CL/F | 29.7 | 0.084533 |
| V/F | 22.1 | 0.047686 |
| HILL | 4.05 | 0.001639 |

No IIV estimates were reported in Table 2 for KA, TAU, EMAX, or EC50.

A diagonal OMEGA matrix was assumed in this reconstruction.

$$
\Omega =
\begin{bmatrix}
0.084533 & 0 & 0 \\
0 & 0.047686 & 0 \\
0 & 0 & 0.001639
\end{bmatrix}
$$

## **Residual Unexplained Variability (RUV)**

An additive residual error model was implemented for PK, and a proportional residual error model was implemented for PD.

| Component | Error Model | Estimate | Unit | RSE (%) | Variance (σ²) |
|---|---|---:|---|---:|---:|
| PK | Additive | 23.0 | ng/mL | 11.7 | 529 |
| PD | Proportional | 40.4 | % | 1.52 | 0.163216 |

### **PK Residual Error**

$$
C_{obs} = C_{pred} + \epsilon_{PK}
$$

$$
\epsilon_{PK} \sim N(0,529)
$$

### **PD Residual Error**

$$
R_{obs} = R_{pred}(1+\epsilon_{PD})
$$

$$
\epsilon_{PD} \sim N(0,0.163216)
$$

## **Model Reconstruction and Simulation**

The Chae PK/PD model was reconstructed based on the reported population PK/PD parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations of systemic metformin exposure and glucose-lowering effects.

The model incorporates creatinine clearance as a covariate on CL/F and a three-step signal transduction model to characterize the delayed pharmacodynamic response.

## **NONMEM Code**

```fortran
$PROBLEM CHAE METFORMIN POPPKPD MODEL 2012

$INPUT ID TIME AMT DV EVID MDV CMT RATE CLCR

$DATA metformin_chae_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN6 TRANS1 TOL=6

$MODEL
COMP=(GUT,DEFDOSE)
COMP=(CENT,DEFOBSERVATION)
COMP=(M1)
COMP=(M2)
COMP=(M3)

$PK

TVKA   = THETA(1)
TVCL   = THETA(2)
TVV    = THETA(3)
POW    = THETA(4)

TAU    = THETA(5)
EMAX   = THETA(6)
EC50   = THETA(7)
TVHILL = THETA(8)

REFCLCR = 106.5

KA = TVKA

CL = TVCL*(CLCR/REFCLCR)**POW*EXP(ETA(1))

V = TVV*EXP(ETA(2))

HILL = TVHILL*EXP(ETA(3))

; PK concentration in ng/mL
S2 = V/1000

; PD response in percent
S5 = 1

$DES

CP = MAX(0,1000*A(2)/V)

DR = EMAX*CP**HILL/(EC50**HILL+CP**HILL)

DADT(1) = -KA*A(1)

DADT(2) = KA*A(1)-(CL/V)*A(2)

DADT(3) = (DR-A(3))/TAU

DADT(4) = (A(3)-A(4))/TAU

DADT(5) = (A(4)-A(5))/TAU

$ERROR

IPRED = F

; Additive PK error
Y = IPRED + EPS(1)

; Proportional PD error
IF (CMT.EQ.5) THEN
  Y = IPRED*(1+EPS(2))
ENDIF

IRES = DV-IPRED

CPRED = 1000*A(2)/V
RPD = A(5)

$THETA
(0, 0.41)     ; KA (1/h)
(0, 52.6)     ; CL/F (L/h)
(0, 113)      ; V/F (L)
(0, 0.782)    ; CLCR power coefficient
(0, 0.50)     ; TAU (h)
(0, 19.8)     ; EMAX (%)
(0, 3680)     ; EC50 (ng/mL)
(0, 0.55)     ; HILL

$OMEGA
0.084533      ; ETA_CL
0.047686      ; ETA_V
0.001639      ; ETA_HILL

$SIGMA
529           ; Additive PK error variance
0.163216      ; Proportional PD error variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED CPRED RPD CLCR KA CL V TAU EMAX EC50 HILL
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_chae_tab.csv
```

The NONMEM implementation uses the following compartment identifiers:

| CMT | Compartment | Description |
|---:|---|---|
| 1 | GUT | Oral dosing compartment |
| 2 | CENT | Plasma metformin concentration (ng/mL) |
| 3 | M1 | First signal transduction compartment |
| 4 | M2 | Second signal transduction compartment |
| 5 | M3 | Predicted glucose-lowering effect (%) |

The current control stream is intended for simulation using the published parameters. The original sequential PK/PD estimation procedure is not reproduced by this control stream.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pkpd <- '
$PROB
- Chae 2012 metformin
- One-compartment PK model
- Three-step signal transduction PD model
- DOI: 10.1111/j.1365-2125.2012.04260.x

$PARAM @annotated
KA       : 0.41  : Absorption rate constant (1/h)
CL       : 52.6  : Apparent clearance (L/h)
V        : 113   : Apparent volume of distribution (L)

POW      : 0.782 : CLCR exponent on CL/F
CLCR     : 106.5 : Creatinine clearance (mL/min)
REF_CLCR : 106.5 : Reference creatinine clearance (mL/min)

TAU      : 0.50  : Mean transit time (h)
EMAX     : 19.8  : Maximum stimulation (%)
EC50     : 3680  : Half-maximal stimulation concentration (ng/mL)
HILL     : 0.55  : Hill coefficient

$CMT @annotated
GUT  : Dosing/absorption compartment (mg)
CENT : Central compartment (mg)
M1   : First signal transduction compartment (%)
M2   : Second signal transduction compartment (%)
M3   : Third signal transduction compartment (%)

$OMEGA @labels ETA_CL ETA_V ETA_HILL
0.084533
0.047686
0.001639

$SIGMA @labels EPS_ADD_PK EPS_PROP_PD
529
0.163216

$MAIN

double KAi = KA;

double CLi = CL *
             pow(CLCR/REF_CLCR, POW) *
             exp(ETA_CL);

double Vi = V * exp(ETA_V);

double HILLi = HILL * exp(ETA_HILL);

$ODE

dxdt_GUT = -KAi * GUT;

dxdt_CENT = KAi * GUT - (CLi/Vi) * CENT;

double CP_ODE = fmax(0.0, 1000.0 * CENT/Vi);

double DR = EMAX *
            pow(CP_ODE, HILLi) /
            (pow(EC50, HILLi) + pow(CP_ODE, HILLi));

dxdt_M1 = (DR-M1)/TAU;

dxdt_M2 = (M1-M2)/TAU;

dxdt_M3 = (M2-M3)/TAU;

$TABLE

capture CP_ngmL = 1000.0 * CENT/Vi;

capture IPRED_PK = CP_ngmL;

capture IPRED_PD = M3;

capture DV_PK = IPRED_PK + EPS_ADD_PK;

capture DV_PD = IPRED_PD * (1.0 + EPS_PROP_PD);

capture PD_EFFECT = M3;

$CAPTURE
KAi CLi Vi HILLi
CLCR REF_CLCR POW TAU EMAX EC50
'

mod <- mcode("metformin_chae_pkpd", metformin_pkpd)
```

## **Simulation**

### **Single-Dose Administration**

```r
dose_single <- ev(
  amt = 500,
  cmt = 1
)

out_single <- mod %>%
  zero_re() %>%
  mrgsim(
    events = dose_single,
    end = 24,
    delta = 0.1
  ) %>%
  as_tibble()
```

### **Multiple-Dose Administration**

Metformin 500 mg BID for 14 days, consistent with the regimen investigated in the Monte Carlo simulations described in the original publication.

```r
dose_multiple <- ev(
  amt = 500,
  ii = 12,
  addl = 27,
  cmt = 1
)

out_multiple <- mod %>%
  zero_re() %>%
  mrgsim(
    events = dose_multiple,
    end = 336,
    delta = 0.25
  ) %>%
  as_tibble()
```

### **PK Concentration-Time Profile**

```r
ggplot(out_multiple, aes(time, CP_ngmL)) +
  geom_line() +
  labs(
    title = "Metformin - Chae et al. (2012)",
    subtitle = "500 mg BID",
    x = "Time (h)",
    y = "Plasma metformin concentration (ng/mL)"
  ) +
  theme_classic()
```

### **PD Response-Time Profile**

```r
ggplot(out_multiple, aes(time, PD_EFFECT)) +
  geom_line() +
  labs(
    title = "Metformin PD - Chae et al. (2012)",
    subtitle = "500 mg BID",
    x = "Time (h)",
    y = "Glucose-lowering effect (%)"
  ) +
  theme_classic()
```

## **Note**

The pharmacokinetics of metformin were best described by a one-compartment model with first-order absorption and elimination. Creatinine clearance was identified as an influential covariate on CL/F.

The three-step signal transduction model was selected to describe the delayed glucose-lowering effect of metformin.

An apparent inconsistency was identified between the final PK equations and Table 2 of the original publication. The reported equations include an exponential random effect on KA, whereas Table 2 reports IIV for CL/F and V/F but not KA. The current reconstruction prioritizes the parameter estimates and IIV assignments reported in Table 2.

The model was originally developed in healthy male volunteers with normal renal function. Its applicability to patients with T2DM was subsequently explored through Monte Carlo simulations.

The predicted PD response is expressed as a percentage glucose-lowering effect relative to the control condition, rather than an absolute fasting plasma glucose concentration.

Extrapolation to patients with renal impairment, other demographic populations, or alternative dosing regimens requires further evaluation.

## **Model Verification**

- Population PK/PD parameter extraction: Completed.
- Structural equations: Reconstructed from the original publication.
- NONMEM execution verification: Pending.
- R (mrgsolve) execution verification: Pending.
- Cross-platform verification: Pending.
- Replication of published concentration-response profiles: Pending.

Updated 11/30/2026, by Merilyn.
