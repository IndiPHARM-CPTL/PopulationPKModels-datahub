# **Metformin – Duong et al. (2013)**

**Drug class:** Biguanide

**Model type:** PopPK model

**Patient population:** Healthy, patients with T2DM (n = 305)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Duong JK, Kumar SS, Kirkpatrick CM, Greenup LC, Arora M, Lee TC, Timmins P, Graham GG, Furlong TJ, Greenfield JR,
Williams KM, Day RO. Population pharmacokinetics of metformin in healthy subjects and patients with type 2 diabetes mellitus: simulation of
doses according to renal function. Clin Pharmacokinet. 2013;52(5):373–384. DOI: [10.1007/s40262-013-0046-9](https://doi.org/10.1007/s40262-013-0046-9)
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

| Baseline Characteristics | Study A | Study B | Study C |
|---|---|---|---|
| Population | Patients with T2DM | Healthy Caucasian | Healthy Malaysian |
| Sample size | 120 | 16 | 169 |
| Age (years) | 65 (39–86) | 27 (19–40) | 23 (18–47) |
| Total body weight (kg) | 86 (53–165) | 70 (53–103) | 58 (41–88) |
| Reported dose (mg) | 1500 (250–3000) | 1000 (500–2000) | 500 (500–1000) |

| Study Characteristics | Value |
|---|---|
| Total sample size | 305 |
| Formulations | IR and ER |
| Original modeling software | NONMEM |

## **Structural Model**

- Two-compartment model with first-order elimination.
- IR formulation: first-order absorption.
- XR formulation: zero-order absorption.
- Absorption lag time.
- Dose- and formulation-dependent relative bioavailability.
- Creatinine clearance as a covariate on CL/F.
- Total body weight as a covariate on central volume of distribution.
- Correlated IIV and interoccasion variability (IOV).

## **Model Equations**

### **Immediate-Release Formulation**

```math
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
```

```math
\frac{dA_{CENT}}{dt} =
K_a A_{GUT}
-\frac{CL}{V_1}A_{CENT}
-\frac{Q}{V_1}A_{CENT}
+\frac{Q}{V_2}A_{PERI}
```

```math
\frac{dA_{PERI}}{dt} =
\frac{Q}{V_1}A_{CENT}
-\frac{Q}{V_2}A_{PERI}
```

### **Extended-Release Formulation**

Zero-order absorption rate:

```math
R_{XR} = \frac{Dose \times F_{REL}}{D}
```

```math
\frac{dA_{CENT}}{dt} =
R_{XR}(t)
-\frac{CL}{V_1}A_{CENT}
-\frac{Q}{V_1}A_{CENT}
+\frac{Q}{V_2}A_{PERI}
```

```math
\frac{dA_{PERI}}{dt} =
\frac{Q}{V_1}A_{CENT}
-\frac{Q}{V_2}A_{PERI}
```

The zero-order input is active for the absorption duration D
following the absorption lag time.

Plasma metformin concentration:

```math
C_p = \frac{1000 \times A_{CENT}}{V_1}
```

The metformin dose is expressed in mg, and plasma concentration
is expressed in ng/mL.

## **Population PK Parameters**

The final population PK parameters were extracted from Table 2
of Duong et al. (2013).

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| CL/F | Apparent clearance | 1212 | mL/min | 2.3 |
| V1/F | Apparent central volume of distribution | 149 | L | 4.2 |
| Q/F | Apparent intercompartmental clearance | 201 | mL/min | 5.4 |
| V2/F | Apparent peripheral volume of distribution | 182 | L | 10.3 |
| KA | First-order absorption rate constant | 0.35 | h⁻¹ | 2.5 |
| D | Duration of zero-order absorption | 9.55 | h | 1.4 |
| ALAG | Absorption lag time | 0.4 | h | — |
| REF_CLCR | Reference creatinine clearance | 100 | mL/min | — |
| REF_WT | Reference total body weight | 70 | kg | — |

Clearance parameters were converted from mL/min to L/h:

```math
CL/F = 1212 \times \frac{60}{1000}
= 72.72 \ \text{L/h}
```

```math
Q/F = 201 \times \frac{60}{1000}
= 12.06 \ \text{L/h}
```

### **Relative Bioavailability**

| Formulation and Dose | FREL | RSE (%) |
|---|---:|---:|
| XR 500 mg | 1.26 | 3.2 |
| XR 1000 mg | 1.16 | 2.6 |
| XR 1500 mg | 1.06 | 2.6 |
| XR 2000 mg and reference IR formulation | 1.00 | Fixed |

Relative bioavailability values greater than 1 represent
bioavailability relative to the reference formulation and
do not represent absolute oral bioavailability.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Creatinine clearance (CLCR) | CL/F | Linear scaling |
| Total body weight (TBW) | V1/F | Linear scaling |
| Formulation | Absorption and FREL | Categorical |
| Dose | FREL | Categorical |

Individual clearance calculation:

```math
(CL/F)_i =
72.72 \times
\left(\frac{CLCR_i}{100}\right)
\times e^{\eta_{CL,i}+\kappa_{CL,ij}}
```

Individual central volume of distribution calculation:

```math
(V_1/F)_i =
149 \times
\left(\frac{WT_i}{70}\right)
\times e^{\eta_{V1,i}+\kappa_{V1,ij}}
```

Individual intercompartmental clearance calculation:

```math
(Q/F)_i = 12.06 \times e^{\eta_{Q,i}}
```

Individual peripheral volume of distribution calculation:

```math
(V_2/F)_i = 182 \times e^{\eta_{V2,i}}
```

CLCR is expressed in mL/min and total body weight in kg.
The reference CLCR of 100 mL/min is equivalent to 6 L/h.

The effects of 57 single-nucleotide polymorphisms (SNPs)
in OCT1, OCT2, OCT3, MATE1, and PMAT were investigated.
None were retained as significant covariates.

## **Interindividual Variability (IIV)**

IIV was implemented using exponential random effects.

The reported IIV percentages were converted to variances
assuming lognormal coefficients of variation.

```math
\omega^2 =
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
```

| Parameter | IIV (CV%) | Variance (ω²) | RSE (%) | Shrinkage (%) |
|---|---:|---:|---:|---:|
| CL/F | 34.4 | 0.111842 | 11.6 | 9.1 |
| V1/F | 54.1 | 0.256718 | 11.6 | 17.1 |
| Q/F | 66.0 | 0.361583 | 12.9 | 15.7 |
| V2/F | 75.4 | 0.450130 | 18.0 | 18.6 |

No IIV estimate was reported for KA, D, or ALAG.

### **Correlation between PK Parameters**

| Correlated Parameters | Correlation Coefficient |
|---|---:|
| ETA_CL and ETA_V1 | 0.505 |
| ETA_CL and ETA_Q | 0.710 |
| ETA_V1 and ETA_Q | 0.688 |

Covariance calculation:

```math
\operatorname{Cov}(\eta_i,\eta_j)
= \rho_{ij}\sqrt{\omega_i^2}\sqrt{\omega_j^2}
```

```math
\operatorname{Cov}(\eta_{CL},\eta_{V1})
= 0.505 \times \sqrt{0.111842}
\times \sqrt{0.256718}
= 0.085570
```

```math
\operatorname{Cov}(\eta_{CL},\eta_Q)
= 0.710 \times \sqrt{0.111842}
\times \sqrt{0.361583}
= 0.142779
```

```math
\operatorname{Cov}(\eta_{V1},\eta_Q)
= 0.688 \times \sqrt{0.256718}
\times \sqrt{0.361583}
= 0.209614
```

Variance-covariance matrix:

```math
\Omega =
\begin{bmatrix}
0.111842 & 0.085570 & 0.142779 & 0 \\
0.085570 & 0.256718 & 0.209614 & 0 \\
0.142779 & 0.209614 & 0.361583 & 0 \\
0 & 0 & 0 & 0.450130
\end{bmatrix}
```

The reported correlation structure was retained for CL/F,
V1/F, and Q/F. Random effects on V2/F were assumed independent
of the other PK parameters.

## **Interoccasion Variability (IOV)**

IOV was reported for CL/F and V1/F.

| Parameter | IOV (CV%) | Variance (ω²) | RSE (%) |
|---|---:|---:|---:|
| CL/F | 9.5 | 0.008985 | 45.9 |
| V1/F | 17.9 | 0.031538 | 20.7 |

```math
\kappa_{CL,ij} \sim N(0,0.008985)
```

```math
\kappa_{V1,ij} \sim N(0,0.031538)
```

IOV represents variability in PK parameters between
different occasions within the same individual.

The current implementation supports two study occasions.
Independent occasion-specific random effects were assumed.

## **Residual Unexplained Variability (RUV)**

A combined additive and proportional residual error model
was reported separately for each study.

| Study | Additive Error (mg/L) | Proportional Error (reported) |
|---|---:|---:|
| Study A | 0.018 | 0.271 |
| Study B | 0.004 | 0.245 |
| Study C | 0.001 | 0.131 |

The proportional estimates were provisionally interpreted
as fractional standard deviations (27.1%, 24.5%, and 13.1%),
and the additive estimates as standard deviations in mg/L.

After conversion to ng/mL:

| Study | Additive SD (ng/mL) | Additive Variance | Proportional Variance |
|---|---:|---:|---:|
| Study A | 18 | 324 | 0.073441 |
| Study B | 4 | 16 | 0.060025 |
| Study C | 1 | 1 | 0.017161 |

```math
C_{obs} =
C_{pred}(1+\epsilon_{PROP})+\epsilon_{ADD}
```

Study A corresponds to patients with T2DM and is therefore
the default residual error model for this implementation.

The original RUV parameterization and proportional error
units require further verification.

## **Model Reconstruction and Simulation**

The Duong PK model was reconstructed based on the reported
PK parameters in NONMEM and R with the mrgsolve package
for single-dose and multiple-dose simulations of
concentration-time profiles and derivation of systemic
metformin exposure.

The model incorporates renal function, total body weight,
formulation- and dose-dependent bioavailability, correlated
IIV, IOV, and study-specific residual variability.

## **NONMEM Code**

```NONMEM
$PROBLEM DUONG METFORMIN POPPK MODEL 2013

$INPUT ID TIME AMT DV EVID MDV CMT RATE
WT CLCR FORM FREL OCC STUDY

$DATA metformin_duong_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

TVKA = THETA(1)
TVCL = THETA(2)
TVV1 = THETA(3)
TVQ  = THETA(4)
TVV2 = THETA(5)

DUR   = THETA(6)
TLAG  = THETA(7)

REFWT   = 70
REFCLCR = 100

; Interoccasion variability

IOVCL = ETA(5)
IOVV1 = ETA(6)

IF (OCC.EQ.2) THEN
  IOVCL = ETA(7)
  IOVV1 = ETA(8)
ENDIF

; Individual PK parameters

KA = TVKA

CL = TVCL*(CLCR/REFCLCR)*EXP(ETA(1)+IOVCL)

V2 = TVV1*(WT/REFWT)*EXP(ETA(2)+IOVV1)

Q = TVQ*EXP(ETA(3))

V3 = TVV2*EXP(ETA(4))

; IR: first-order absorption into GUT

F1 = FREL
ALAG1 = TLAG

; XR: zero-order input into central compartment
; RATE = -2 on XR dosing records

F2 = FREL
D2 = DUR
ALAG2 = TLAG

; Concentration in ng/mL

S2 = V2/1000

; Study-specific residual error SDs

ADD_SD = 18
PROP_SD = 0.271

IF (STUDY.EQ.2) THEN
  ADD_SD = 4
  PROP_SD = 0.245
ENDIF

IF (STUDY.EQ.3) THEN
  ADD_SD = 1
  PROP_SD = 0.131
ENDIF

$ERROR

IPRED = F

Y = IPRED*(1+PROP_SD*EPS(2))+ADD_SD*EPS(1)

IRES = DV-IPRED

$THETA
(0,0.35)       ; KA (1/h)
(0,72.72)      ; CL/F (L/h)
(0,149)        ; V1/F (L)
(0,12.06)      ; Q/F (L/h)
(0,182)        ; V2/F (L)
(0,9.55)       ; Zero-order duration (h)
(0,0.4)        ; Absorption lag time (h)

$OMEGA BLOCK(3)
0.111842
0.085570 0.256718
0.142779 0.209614 0.361583

$OMEGA
0.450130       ; ETA_V2
0.008985       ; IOV_CL occasion 1
0.031538       ; IOV_V1 occasion 1
0.008985       ; IOV_CL occasion 2
0.031538       ; IOV_V1 occasion 2

$SIGMA
1 FIX          ; Standardized additive error
1 FIX          ; Standardized proportional error

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
WT CLCR FORM FREL OCC STUDY
IPRED IRES KA CL V2 Q V3 DUR TLAG
IOVCL IOVV1 ADD_SD PROP_SD
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_duong_tab.csv
```

### **NONMEM Dataset**

| Variable | Description | Unit or Coding |
|---|---|---|
| ID | Patient identifier | — |
| TIME | Time | h |
| AMT | Administered dose | mg |
| DV | Plasma concentration | ng/mL |
| WT | Total body weight | kg |
| CLCR | Creatinine clearance | mL/min |
| FORM | Formulation | 1 = IR; 2 = XR |
| FREL | Relative bioavailability | Dose-specific |
| OCC | Study occasion | 1 or 2 |
| STUDY | Study identifier | 1 = A; 2 = B; 3 = C |

| Formulation | EVID | CMT | RATE |
|---|---:|---:|---:|
| IR dosing | 1 | 1 | 0 |
| XR dosing | 1 | 2 | -2 |
| PK observation | 0 | 2 | 0 |

The correct FREL must be provided according to formulation
and dose. WT, CLCR, OCC, and STUDY must be supplied on all
relevant records.

In NONMEM ADVAN4 TRANS4, V2 represents the central volume
and V3 represents the peripheral volume, corresponding to
V1 and V2, respectively, in the original publication.

The zero-order input is a mathematical representation of
oral XR absorption and does not represent intravenous
administration.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Duong 2013 metformin
- Two-compartment population PK model
- IR: first-order absorption
- XR: zero-order absorption

$PARAM @annotated
KA       : 0.35  : First-order absorption rate constant (1/h)
CL       : 72.72 : Apparent clearance (L/h)
V1       : 149   : Central volume of distribution (L)
Q        : 12.06 : Intercompartmental clearance (L/h)
V2       : 182   : Peripheral volume of distribution (L)
DUR      : 9.55  : Zero-order absorption duration (h)
TLAG     : 0.4   : Absorption lag time (h)

WT       : 70    : Total body weight (kg)
CLCR     : 100   : Creatinine clearance (mL/min)

REF_WT   : 70    : Reference total body weight (kg)
REF_CLCR : 100   : Reference creatinine clearance (mL/min)

FORM     : 1     : Formulation (1 = IR; 2 = XR)
FREL     : 1     : Relative bioavailability
OCC      : 1     : Study occasion (1 or 2)
STUDY    : 1     : Study identifier (1 = A; 2 = B; 3 = C)

$CMT @annotated
GUT  : Dosing/absorption compartment (mg)
CENT : Central compartment (mg)
PERI : Peripheral compartment (mg)

$OMEGA @block @labels ETA_CL ETA_V1 ETA_Q
0.111842
0.085570 0.256718
0.142779 0.209614 0.361583

$OMEGA @labels ETA_V2 IOV_CL1 IOV_V1_1 IOV_CL2 IOV_V1_2
0.450130
0.008985
0.031538
0.008985
0.031538

$SIGMA @labels EPS_ADD EPS_PROP
1
1

$MAIN

// Interoccasion variability

double IOVCL = OCC == 2 ? ETA(7) : ETA(5);

double IOVV1 = OCC == 2 ? ETA(8) : ETA(6);

// Individual PK parameters

double KAi = KA;

double CLi = CL *
             (CLCR/REF_CLCR) *
             exp(ETA(1) + IOVCL);

double V1i = V1 *
             (WT/REF_WT) *
             exp(ETA(2) + IOVV1);

double Qi = Q * exp(ETA(3));

double V2i = V2 * exp(ETA(4));

// Formulation-dependent absorption

F_GUT = FREL;

F_CENT = FREL;

ALAG_GUT = TLAG;

ALAG_CENT = TLAG;

D_CENT = FORM == 2 ? DUR : 0.0;

// Study-specific residual error SDs

double ADD_SD = 18.0;

double PROP_SD = 0.271;

if(STUDY == 2) {
  ADD_SD = 4.0;
  PROP_SD = 0.245;
}

if(STUDY == 3) {
  ADD_SD = 1.0;
  PROP_SD = 0.131;
}

$ODE

dxdt_GUT = -KAi * GUT;

dxdt_CENT = KAi * GUT
            - (CLi/V1i) * CENT
            - (Qi/V1i) * CENT
            + (Qi/V2i) * PERI;

dxdt_PERI = (Qi/V1i) * CENT
            - (Qi/V2i) * PERI;

$TABLE

capture CP_ngmL = 1000.0 * CENT/V1i;

capture IPRED = CP_ngmL;

capture DV = IPRED * (1.0 + PROP_SD*EPS(2))
             + ADD_SD*EPS(1);

$CAPTURE
KAi CLi V1i Qi V2i
WT CLCR FORM FREL DUR TLAG
OCC STUDY IOVCL IOVV1 ADD_SD PROP_SD
'

mod <- mcode("metformin_duong_pk", metformin_pk)
```

## **Relative Bioavailability Function**

```r
get_frel <- function(dose, formulation) {

  if (formulation == "IR") {
    return(1)
  }

  if (formulation == "XR") {

    values <- c(
      "500"  = 1.26,
      "1000" = 1.16,
      "1500" = 1.06,
      "2000" = 1.00
    )

    result <- unname(values[as.character(dose)])

    if (is.na(result)) {
      stop("XR dose-dependent FREL is not established.")
    }

    return(result)
  }

  stop("Formulation must be IR or XR.")
}
```

## **Simulation**

### **Immediate-Release Formulation**

```r
dose <- 500

ev_ir <- ev(
  amt = dose,
  cmt = 1,
  rate = 0
)

out_ir <- mod %>%
  param(
    FORM = 1,
    FREL = get_frel(dose, "IR"),
    WT = 70,
    CLCR = 100,
    STUDY = 1,
    OCC = 1
  ) %>%
  zero_re() %>%
  mrgsim(
    events = ev_ir,
    end = 48,
    delta = 0.1
  ) %>%
  as_tibble()
```

### **Extended-Release Formulation**

```r
dose <- 500

ev_xr <- ev(
  amt = dose,
  cmt = 2,
  rate = -2
)

out_xr <- mod %>%
  param(
    FORM = 2,
    FREL = get_frel(dose, "XR"),
    WT = 70,
    CLCR = 100,
    STUDY = 1,
    OCC = 1
  ) %>%
  zero_re() %>%
  mrgsim(
    events = ev_xr,
    end = 48,
    delta = 0.1
  ) %>%
  as_tibble()
```

### **Comparison of IR and XR Formulations**

```r
out_combined <- bind_rows(
  out_ir %>% mutate(Formulation = "IR"),
  out_xr %>% mutate(Formulation = "XR")
)

ggplot(
  out_combined,
  aes(time, CP_ngmL, color = Formulation)
) +
  geom_line(linewidth = 0.8) +
  labs(
    title = "Metformin – Duong et al. (2013)",
    subtitle = "Single-dose administration: 500 mg",
    x = "Time (h)",
    y = "Plasma metformin concentration (ng/mL)"
  ) +
  theme_classic()
```

## **Note**

- Unlike the one-compartment models reported by Hong et al. (2008)
  and Bardin et al. (2012), this model describes metformin
  pharmacokinetics using a two-compartment model.

- The model incorporates both IR and XR formulations with different
  absorption kinetics and dose-dependent relative bioavailability.

- Creatinine clearance and total body weight were identified as
  significant covariates on CL/F and central volume of
  distribution, respectively.

- None of the 57 investigated transporter SNPs were retained
  as significant covariates.

- Relatively high IIV was reported for central volume,
  intercompartmental clearance, and peripheral volume of
  distribution.

- The linear relationship between CL/F and CLCR predicts
  zero clearance at CLCR = 0. Extrapolation to patients with
  anuria, end-stage renal disease, or dialysis requires a
  separate model or further evaluation.

- The relatively high RSE of several residual error and
  interoccasion variability estimates should be considered
  when interpreting population simulation results.

- The current reconstruction assumes independent IOV effects
  and supports two study occasions. An occasion should not
  automatically be interpreted as each individual dose.

- The exact formulation-specific lag time assignment, dose
  convention, IIV conversion convention, and residual error
  parameterization require further verification against the
  original Methods section.

- The reconstructed model is intended for research purposes.
  Model-derived exposure predictions do not constitute
  independently validated clinical dosing recommendations.

**Model verification status:** Provisional; NONMEM and
mrgsolve execution and cross-platform verification pending.

Updated 12/04/2026.
