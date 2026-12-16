
# **Sitagliptin – Kim et al. (2013)**

**Drug class:** DPP-4 inhibitor

**Model type:** PopPK model reconstruction

**Patient population:** 12 healthy male volunteers

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Kim BH, Kim SE, Kang D, Lim KS, Kim JR, Jang IJ, Shin SG, Yoon SH, Cho JY, Yu KS.
Pharmacokinetic–pharmacodynamic modelling of biomarker response to sitagliptin in healthy volunteers.
Basic Clin Pharmacol Toxicol. 2013;113(2):113–125.
DOI: [10.1111/bcpt.12068](https://doi.org/10.1111/bcpt.12068)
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
| Patient population | Healthy male volunteers |
| Sample size for PK analysis | 12 |
| Male | 12 (100%) |
| Age (years), mean ± SD | 25.3 ± 2.7 |
| Body weight (kg), mean ± SD | 68.9 ± 8.1 |
| Height (cm), mean ± SD | 173.4 ± 4.4 |
| Dose levels | 25, 50, and 100 mg |
| Administration route | Oral |
| Dosing frequency | Once daily |
| Treatment duration per dose level | 4 days |
| Washout duration | 5 days |
| Bioanalytical method | LC-MS/MS |
| LLOQ | 0.5 ng/mL |
| Calibration range | 0.5–1,000 ng/mL |

### **Study Characteristics**

| Study | Population | Sample Size | Model |
|---|---|---:|---|
| Study 1 | Healthy male volunteers taking sitagliptin | 12 | PK and PD |
| Study 2 | Healthy male volunteers on placebo | 20 | PD only |

## **Structural Model**

- Two-compartment model with first-order absorption and elimination.

```mermaid
flowchart LR
    A["Absorption compartment"] -->|Ka| B["Central compartment"]
    B -->|"Q/V2"| C["Peripheral compartment"]
    C -->|"Q/V3"| B
    B -->|"CL/V2"| D["Elimination"]
```

## **Model Equations**

### **Absorption Compartment**

```math
\frac{dA_{GUT}}{dt}
=
-K_aA_{GUT}
```

### **Central Compartment**

```math
\frac{dA_{CENT}}{dt}
=
K_aA_{GUT}
-
\frac{CL}{V_2}A_{CENT}
-
\frac{Q}{V_2}A_{CENT}
+
\frac{Q}{V_3}A_{PERIPH}
```

### **Peripheral Compartment**

```math
\frac{dA_{PERIPH}}{dt}
=
\frac{Q}{V_2}A_{CENT}
-
\frac{Q}{V_3}A_{PERIPH}
```

### **Predicted Plasma Concentration**

```math
C_p
=
\frac{1000A_{CENT}}{V_2}
```

The administered dose and compartment amounts are expressed in mg, time in hours, and plasma concentrations in ng/mL.

## **Population PK Parameters**

The final population PK parameters were obtained from Table 3 of Kim et al. (2013).

| Parameter | Description | Estimate | Unit | RSE (%) | Bootstrap Median (95% CI) |
|---|---|---:|---|---:|---|
| KA | Absorption rate constant | 1.56 | h⁻¹ | 23.01 | 1.64 (1.09–2.47) |
| CL/F | Apparent clearance | 39.5 | L/h | 5.62 | 39.1 (36.2–42.6) |
| Q/F | Apparent intercompartmental clearance | 11.1 | L/h | 9.01 | 11.1 (9.67–13.06) |
| V2/F | Apparent central volume of distribution | 269 | L | 5.76 | 266 (249–285) |
| V3/F | Apparent peripheral volume of distribution | 102 | L | 7.70 | 101 (91.2–113) |

## **Covariates**

No demographic or clinical covariate relationships were reported in the final population PK model.

The individual PK parameters are calculated using the population typical values and interindividual random effects.

### **Individual Clearance**

```math
(CL/F)_i
=
39.5e^{\eta_{CL,i}}
```

### **Individual Intercompartmental Clearance**

```math
(Q/F)_i
=
11.1e^{\eta_{Q,i}}
```

### **Individual Central Volume of Distribution**

```math
(V_2/F)_i
=
269e^{\eta_{V2,i}}
```

### **Individual Absorption Rate Constant**

```math
K_{a,i}
=
1.56e^{\eta_{KA,i}}
```

### **Peripheral Volume of Distribution**

```math
(V_3/F)_i=102
```

No interindividual variability was included for V3/F.

## **Interindividual Variability (IIV)**

Interindividual variability was described using exponential random effects.

```math
P_i=P_{TV}e^{\eta_i}
```

The original publication reported IIV as coefficients of variation (CV%).

```math
CV(\%)
=
100\sqrt{e^{\omega^2}-1}
```

Therefore, the reported CV values were converted to variances using:

```math
\omega^2
=
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
```

| Parameter | Reported IIV (CV%) | Variance (ω²) | RSE (%) |
|---|---:|---:|---:|
| CL/F | 19.3 | 0.03657 | 32.69 |
| Q/F | 24.0 | 0.05600 | 73.84 |
| V2/F | 19.0 | 0.03546 | 56.66 |
| KA | 77.7 | 0.47233 | 19.17 |
| V3/F | Not estimated | — | — |

### **Covariance Between CL/F and V2/F**

The original publication reported a covariance between the random effects of apparent clearance and apparent central volume of distribution.

| Random Effects | Reported Covariance | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| ETA_CL and ETA_V2 | 0.032 | 33.86 | 0.033 (0.018–0.050) |

The reported covariance can be directly implemented as an off-diagonal element in the OMEGA matrix.

The corresponding calculated correlation coefficient is:

```math
\rho_{CL,V2}
=
\frac{0.032}
{\sqrt{0.03657\times0.03546}}
\approx0.889
```

### **Variance-Covariance Matrix**

The parameter order is CL/F, Q/F, V2/F, and KA.

```math
\Omega=
\begin{bmatrix}
0.03657 & 0 & 0.0320 & 0\\
0 & 0.05600 & 0 & 0\\
0.0320 & 0 & 0.03546 & 0\\
0 & 0 & 0 & 0.47233
\end{bmatrix}
```

Other random-effect covariances were not reported and were set to zero.

## **Residual Unexplained Variability (RUV)**

The original publication described a proportional residual error model.

```math
C_{obs,ij}
=
C_{pred,ij}(1+\epsilon_{PROP,ij})
```

| Parameter | Reported Estimate | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| Proportional residual error (CV%) | 28.6 | 4.51 | 28.3 (26.2–30.4) |

Proportional residual standard deviation:

```math
SD_{PROP}
=
\frac{28.6}{100}
=
0.286
```

Proportional residual variance:

```math
\sigma^2_{PROP}
=
0.286^2
=
0.081796
```

```math
\epsilon_{PROP}\sim N(0,0.081796)
```

| Residual Error | SD | Variance (σ²) |
|---|---:|---:|
| Proportional | 0.286 | 0.081796 |

No additive residual error was reported for the final PK model.

The conventional proportional normal error model was adopted for this reconstruction. The original NONMEM control stream was not available for independent verification.

## **Model Evaluation**

The two-compartment model was selected over the one-compartment model, with an improvement in objective function value of 143.255.

The original model was evaluated using diagnostic plots, bootstrap analysis, and visual predictive checks.

| Model Evaluation | Value |
|---|---:|
| Bootstrap replicates attempted | 2,000 |
| Successful PK bootstrap replicates | 1,295 |
| Bootstrap success rate | 64.75% |

The relatively low bootstrap success rate and substantial RSE values for some IIV parameters suggest uncertainty in the random-effect estimates.

## **Model Reconstruction and Simulation**

The Kim PK model was reconstructed using the reported population PK parameters in NONMEM and R with the mrgsolve package.

The reconstructed model allows:

- Single-dose and multiple-dose simulations.
- Typical and population concentration-time profiles.
- Derivation of systemic sitagliptin exposure.
- Estimation of Cmax, Tmax, Cmin, and AUC.
- Simulation of correlated interindividual variability.

Only the pharmacokinetic component of the original PK/PD model is implemented.

## **NONMEM Code**

```NONMEM
$PROBLEM SITAGLIPTIN POPPK MODEL
; Kim et al. (2013)
; DOI: 10.1111/bcpt.12068

$INPUT ID TIME AMT DV EVID MDV CMT RATE

$DATA sitagliptin_kim_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

TVCL = THETA(1)
TVQ  = THETA(2)
TVV2 = THETA(3)
TVV3 = THETA(4)
TVKA = THETA(5)

CL = TVCL*EXP(ETA(1))

Q = TVQ*EXP(ETA(2))

V2 = TVV2*EXP(ETA(3))

V3 = TVV3

KA = TVKA*EXP(ETA(4))

; Convert concentration from mg/L to ng/mL

S2 = V2/1000

$ERROR

IPRED = F

Y = IPRED*(1+EPS(1))

IRES = DV-IPRED

$THETA

(0,39.5)       ; CL/F (L/h)
(0,11.1)       ; Q/F (L/h)
(0,269)        ; V2/F (L)
(0,102)        ; V3/F (L)
(0,1.56)       ; KA (1/h)

$OMEGA BLOCK(4)

0.03657
0       0.05600
0.0320  0       0.03546
0       0       0       0.47233

$SIGMA

0.081796       ; Proportional residual variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED IRES KA CL Q V2 V3
NOPRINT ONEHEADER NOAPPEND
FILE=sitagliptin_kim_tab.csv
```

### **NONMEM Dataset Requirements**

| Variable | Description | Unit |
|---|---|---|
| ID | Subject identifier | — |
| TIME | Time | h |
| AMT | Administered sitagliptin dose | mg |
| DV | Plasma sitagliptin concentration | ng/mL |
| EVID | Event identifier | — |
| MDV | Missing dependent variable indicator | — |
| CMT | Compartment identifier | — |
| RATE | Administration rate | mg/h |

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

sitagliptin_pk <- '
$PROB
- Sitagliptin PopPK model
- Kim et al. (2013)
- DOI: 10.1111/bcpt.12068

$PARAM @annotated

CL : 39.5 : Apparent clearance (L/h)
Q  : 11.1 : Apparent intercompartmental clearance (L/h)
V2 : 269  : Apparent central volume of distribution (L)
V3 : 102  : Apparent peripheral volume of distribution (L)
KA : 1.56 : Absorption rate constant (1/h)

$CMT @annotated

GUT    : Dosing/absorption compartment (mg)
CENT   : Central compartment (mg)
PERIPH : Peripheral compartment (mg)

$OMEGA @block @labels ETA_CL ETA_Q ETA_V2 ETA_KA

0.03657
0       0.05600
0.0320  0       0.03546
0       0       0       0.47233

$SIGMA @labels EPS_PROP

0.081796

$MAIN

double CLi = CL*exp(ETA_CL);

double Qi = Q*exp(ETA_Q);

double V2i = V2*exp(ETA_V2);

double V3i = V3;

double KAi = KA*exp(ETA_KA);

$ODE

dxdt_GUT = -KAi*GUT;

dxdt_CENT = KAi*GUT
            - (CLi/V2i)*CENT
            - (Qi/V2i)*CENT
            + (Qi/V3i)*PERIPH;

dxdt_PERIPH = (Qi/V2i)*CENT
              - (Qi/V3i)*PERIPH;

$TABLE

capture CP_ngmL = 1000.0*CENT/V2i;

capture IPRED = CP_ngmL;

capture DV = IPRED*(1.0 + EPS_PROP);

$CAPTURE

CLi Qi V2i V3i KAi

'

mod <- mcode("sitagliptin_kim_pk", sitagliptin_pk)
```

## **Simulation Example**

### **Single-Dose Administration**

```r
mod_typical <- mod %>%
  zero_re()

dose_event <- ev(
  amt = 100,
  cmt = 1
)

out_sd <- mod_typical %>%
  mrgsim(
    events = dose_event,
    end = 48,
    delta = 0.1
  ) %>%
  as_tibble()

ggplot(out_sd, aes(time, CP_ngmL)) +
  geom_line(
    linewidth = 1,
    color = "steelblue"
  ) +
  labs(
    x = "Time (h)",
    y = "Sitagliptin concentration (ng/mL)"
  ) +
  theme_classic()
```

### **Multiple-Dose Administration**

```r
dose_event <- ev(
  amt = 100,
  cmt = 1,
  ii = 24,
  addl = 9
)

out_md <- mod_typical %>%
  mrgsim(
    events = dose_event,
    end = 240,
    delta = 0.1
  ) %>%
  as_tibble()

ggplot(out_md, aes(time, CP_ngmL)) +
  geom_line(
    linewidth = 1,
    color = "steelblue"
  ) +
  labs(
    x = "Time (h)",
    y = "Sitagliptin concentration (ng/mL)"
  ) +
  theme_classic()
```

## **Note**

- The original model was developed using PK data from only 12 healthy young male volunteers. Its applicability to patients with T2DM, older adults, female patients, and patients with renal impairment has not been established.

- No renal function covariate was incorporated into the final population PK model, despite the importance of renal elimination for sitagliptin.

- The authors observed comparatively higher renal clearance and lower systemic exposure than those reported in previous studies conducted in Western populations. These cross-study differences do not establish ethnicity as an independent determinant of sitagliptin clearance.

- The estimated IIV of KA was relatively high (77.7%), suggesting considerable variability in absorption.

- A strong positive correlation between CL/F and V2/F was retained in the reconstructed model.

- Only 64.75% of the PK bootstrap replicates converged successfully with a successful covariance step. The relatively high RSE values of certain IIV estimates indicate potential uncertainty in their estimation.

- This reconstruction describes only the PK component of the original publication. The PD models of DPP-4 inhibition, glucose, and active GLP-1 are not implemented.

- Independent validation of the reconstructed model against the original patient-level dataset has not been performed.

Updated 12/16/2026, by Merilyn.
