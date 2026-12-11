# **Metformin – Yoon et al. (2013)**

**Drug class:** Biguanide

**Model type:** PopPK model - OCT - transporters

**Patient population:** Healthy Korean male volunteers (n = 96)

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
| Study design | Retrospective analysis of five bioequivalence studies |
| Dose | Single oral dose of 500 mg |
| Formulation | Immediate-release metformin |
| Administration condition | Fasting |

## **Structural Model**

- One-compartment model with first-order absorption and elimination.
- Absorption lag time.
- OCT2 and OCTN1 genetic polymorphisms as covariates on CL/F.
- Body weight as a covariate on V/F.
- Exponential interindividual variability on CL/F, V/F, KA, and TLAG.
- Proportional residual error model.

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

At each oral dose administration, metformin enters the absorption compartment after the absorption lag time:

```math
A_{GUT}((t+T_{lag})^+)
=
A_{GUT}((t+T_{lag})^-)+Dose
```

Metformin amounts are expressed in mg, time in hours, and serum concentrations in ng/mL.

## **Population PK Parameters**

The final population PK parameters were reconstructed from Table III of Yoon et al. (2013).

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

*The reference body weight was assumed to be the reported population mean of 67.74 kg. The coefficient was implemented as a linear effect of body weight centered on this reference value.

### **Bootstrap Results**

| Parameter | Bootstrap Median | 95% CI |
|---|---:|---|
| KA | 0.248 | 0.234–0.263 |
| CL/F | 135 | 104–172 |
| V/F | 112 | 97.4–129 |
| TLAG | 0.182 | 0.147–0.217 |
| THETA_OCT2 | -0.222 | -0.329 to -0.0814 |
| THETA_OCTN1 | -0.234 | -0.399 to -0.0150 |
| THETA_BW | 0.0180 | 0.00330–0.0343 |

The bootstrap validation was performed using 1,000 replicates.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| OCT2-808G>T | CL/F | Categorical, fractional change |
| OCTN1-917C>T | CL/F | Categorical, fractional change |
| Body weight (WT) | V/F | Linear |

### **Individual Clearance**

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

### **Individual Volume of Distribution**

```math
(V/F)_i =
112
\times
[1+0.0183 \times (WT_i-67.74)]
\times
e^{\eta_V}
```

The body weight effect was implemented as a centered linear relationship for model reconstruction.

### **Individual Absorption Rate Constant**

```math
K_{a,i}
=
0.248 \times e^{\eta_{KA}}
```

### **Individual Absorption Lag Time**

```math
T_{lag,i}
=
0.182 \times e^{\eta_{TLAG}}
```

## **Pharmacogenetic Covariates**

### **Genotype Coding**

The genetic covariates were implemented using a dominant genetic model. Heterozygous and homozygous variant carriers were categorized together.

| Gene | Polymorphism | Genotype | Indicator |
|---|---|---|---:|
| SLC22A2 (OCT2) | 808G>T | GG | 0 |
| SLC22A2 (OCT2) | 808G>T | GT or TT | 1 |
| SLC22A4 (OCTN1) | 917C>T | CC | 0 |
| SLC22A4 (OCTN1) | 917C>T | CT or TT | 1 |

### **Reported Variant Allele Frequencies**

| Gene | Polymorphism | Variant Allele Frequency | Retained in Final Model |
|---|---|---:|---|
| OCT1 | 1022C>T | 13.5% | No |
| OCT2 | 602C>T | 0.5% | No |
| OCT2 | 808G>T | 7.8% | Yes |
| OCTN1 | 917C>T | 62.5% | Yes |
| MATE1 | 191G>A | 0.5% | No |
| MATE1 | 373C>T | 0.5% | No |
| MATE2-K | 130G>A | 45.8% | No |

Allele frequencies are not equivalent to the prevalence of variant carriers.

### **Effect of OCT2 Polymorphism on CL/F**

```math
CL/F =
136 \times (1-0.248)
```

```math
CL/F = 102.272 \ \mathrm{L/h}
```

The OCT2 variant was associated with a 24.8% reduction in apparent clearance.

### **Effect of OCTN1 Polymorphism on CL/F**

```math
CL/F =
136 \times (1-0.234)
```

```math
CL/F = 104.176 \ \mathrm{L/h}
```

The OCTN1 variant was associated with a 23.4% reduction in apparent clearance.

### **Combined Effect of OCT2 and OCTN1 Polymorphisms**

```math
CL/F =
136 \times (1-0.248)
\times (1-0.234)
```

```math
CL/F = 78.340 \ \mathrm{L/h}
```

Percentage reduction in clearance:

```math
\left(1-\frac{78.340}{136}\right)
\times 100
=
42.40\%
```

### **Genotype-Specific Population Clearance**

| OCT2 | OCTN1 | Typical CL/F (L/h) | Change in CL/F (%) |
|---|---|---:|---:|
| Wild type | Wild type | 136.00 | Reference |
| Variant | Wild type | 102.27 | -24.8 |
| Wild type | Variant | 104.18 | -23.4 |
| Variant | Variant | 78.34 | -42.4 |

These values represent typical population clearance before incorporating individual random effects.

### **Theoretical Effect on Systemic Exposure**

Assuming linear pharmacokinetics:

```math
AUC_{0-\infty} =
\frac{Dose}{CL/F}
```

Relative exposure compared with the combined wild-type genotype:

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

These values are model-derived theoretical exposure ratios, not directly observed clinical outcomes.

## **IIV**

Interindividual variability was described using exponential random effects.

```math
P_i =
P_{TV} \times e^{\eta_i}
```

```math
\eta \sim N(0,\Omega)
```

The original publication reported IIV directly as variance (ω²). Therefore, the reported estimates were incorporated without further conversion.

| Parameter | Variance (ω²) | ETA SD | RSE (%) | Shrinkage (%) |
|---|---:|---:|---:|---:|
| CL/F | 0.0800 | 0.283 | 13.4 | 1.20 |
| V/F | 0.295 | 0.543 | 15.4 | 11.7 |
| KA | 0.0572 | 0.239 | 9.63 | 12.0 |
| TLAG | 0.281 | 0.530 | 24.6 | 24.8 |

### **Variance-Covariance Matrix**

No covariance terms were reported in Table III. The reconstructed model therefore assumes independent random effects.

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

### **Bootstrap Results for IIV**

| Parameter | Bootstrap Median | 95% CI |
|---|---:|---|
| CL/F | 0.0800 | 0.0600–0.106 |
| V/F | 0.287 | 0.207–0.387 |
| KA | 0.0561 | 0.0461–0.0680 |
| TLAG | 0.278 | 0.167–0.441 |

## **IOV**

No interoccasion variability was reported in the final model.

## **RUV**

A proportional residual error model was implemented.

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

Calculation of residual error standard deviation:

```math
\sigma_{PROP}
=
\sqrt{0.0291}
=
0.1706
```

```math
0.1706 \times 100
=
17.06\%
```

The proportional residual error variance of 0.0291 was directly incorporated into NONMEM and mrgsolve.

## **Model Reconstruction and Simulation**

The Yoon PopPK model was reconstructed based on the reported PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations, genotype-specific concentration-time profiles, and derivation of systemic metformin exposure.

## **NONMEM Code**

```nonmem
$PROBLEM YOON METFORMIN POPPK MODEL 2013

; Pharmacogenetic covariates on metformin clearance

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

; Provisional reference body weight

REFWT = 67.74

; Individual absorption rate constant

KA = TVKA*EXP(ETA(3))

; Genetic effects on clearance

CL = TVCL*(1+THOCT2*OCT2)
CL = CL*(1+THOCTN1*OCTN1)
CL = CL*EXP(ETA(1))

; Body weight effect on volume

V = TVV*(1+THBW*(WT-REFWT))
V = V*EXP(ETA(2))

; Absorption lag time

TLAG = TVTLAG*EXP(ETA(4))

ALAG1 = TLAG

; Concentration in ng/mL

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

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Yoon et al. 2013 metformin
- One-compartment model
- First-order absorption and elimination
- Pharmacogenetic covariates on clearance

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

## **Example: Genotype-Specific Simulation**

```r
genotypes <- data.frame(
  ID = 1:4,
  OCT2 = c(0, 1, 0, 1),
  OCTN1 = c(0, 0, 1, 1),
  WT = rep(67.74, 4),
  GENOTYPE = c(
    "OCT2 WT / OCTN1 WT",
    "OCT2 Variant / OCTN1 WT",
    "OCT2 WT / OCTN1 Variant",
    "OCT2 Variant / OCTN1 Variant"
  )
)

dose <- ev(amt = 500, cmt = 1)

out <- mod %>%
  zero_re() %>%
  idata_set(genotypes %>% select(-GENOTYPE)) %>%
  mrgsim(
    events = dose,
    end = 24,
    delta = 0.05
  ) %>%
  as_tibble() %>%
  left_join(
    genotypes %>% select(ID, GENOTYPE),
    by = "ID"
  )

ggplot(out, aes(
  x = time,
  y = CP_ngmL,
  color = GENOTYPE
)) +
  geom_line(linewidth = 1) +
  labs(
    title = "Effect of OCT2 and OCTN1 Polymorphisms",
    subtitle = "Yoon et al. (2013)",
    x = "Time (h)",
    y = "Metformin concentration (ng/mL)",
    color = "Genotype"
  ) +
  theme_bw()
```

The example compares typical concentration-time profiles across four genotype combinations using the single-dose regimen investigated in the original study.

These simulations are intended for research purposes rather than genotype-guided clinical dose selection.

## **Note**

- The model was developed exclusively in healthy Korean male volunteers, which may limit its applicability to female patients, other ethnic populations, older adults, and patients with T2DM.
- The model was developed using single-dose bioequivalence data. Multiple-dose and steady-state simulations require further validation.
- Renal function was not incorporated as a covariate in the final model.
- The OCTN1 covariate coefficient had a relatively high RSE of 61.1%, indicating substantial uncertainty in its estimated effect.
- The genetic covariates were implemented as binary variant-carrier indicators rather than allele counts.
- No homozygous OCT2-808TT subjects were observed in the original study, limiting evaluation of allele-dose effects.
- The reference body weight was assumed to be 67.74 kg, the reported population mean, because the exact centering value could not be confirmed.
- The model exhibits absorption-limited terminal kinetics at the reference parameter values because KA is smaller than the elimination rate constant.
- Independent validation of the reconstructed model against the original individual-level PK data has not been performed.

Updated 12/11/2026, by Merilyn.

