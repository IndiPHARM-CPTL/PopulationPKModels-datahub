# **Metformin – Charles et al. (2006)**

**Drug class:** Biguanide

**Model type:** Maternal–fetal PopPK model - late pregnancy

**Patient population:** Gestational diabetes or T2DM

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Charles B, Norris R, Xiao X, Hague W.
Population pharmacokinetics of metformin in late pregnancy.
Ther Drug Monit. 2006;28(1):67–72. DOI: [10.1097/01.ftd.0000184161.52573.0e](https://doi.org/10.1097/01.ftd.0000184161.52573.0e)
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

## **Study Population**

### **Patient Baseline Characteristics**

| Maternal Characteristics | Value |
|---|---|
| Number of patients | 27 |
| Number of pregnancies | 29 |
| Both maternal and cord samples | 8 |
| Maternal samples only | 4 |
| Cord samples only | 17 |
| Age (years) | 32 (26–43) |
| Body weight (kg) | 88 (50–150) |
| Daily metformin dose (mg/day) | 2000 (1000–3000) |
| Number of maternal plasma samples | 28 |
| Number of samples per patient | 2 (1–7) |
| Sampling time after last maternal dose (h) | 8.1 (0.25–41.2) |
| Maternal plasma concentration (mg/L) | 1.2 (0.1–2.9) |

### **Neonatal Characteristics**

| Baseline Characteristics | Value |
|---|---|
| Sex (male/female) | 6:15 |
| Birth weight (kg) | 3.39 (2.53–4.48) |
| Maternal metformin dose (mg/day) | 2000 (1000–3000) |
| Number of cord plasma samples | 21 |
| Cord blood sampling time after last maternal dose (h) | 13.4 (2.5–41.4) |
| Cord plasma concentration (mg/L) | 0.8 (0.1–2.6) |


## **Structural Model**

- Two-compartment model with first-order oral absorption and elimination.
- Maternal dosing compartment (GUT).
- Maternal central compartment (MAT).
- Fetal distribution compartment (FET).
- First-order equilibration between MAT and FET.
- Maternal oral bioavailability fixed at 0.5; Maternal–fetal partition coefficient (PMF).

## **Model Equations**

$$
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
$$

$$
\frac{dA_{MAT}}{dt} =
K_a A_{GUT}
-\frac{CL}{V_2}A_{MAT}
-\frac{Q}{V_2}A_{MAT}
+\frac{Q}{V_3}A_{FET}
$$

$$
\frac{dA_{FET}}{dt} =
\frac{Q}{V_2}A_{MAT}
-\frac{Q}{V_3}A_{FET}
$$

At each oral dose administration:

$$
A_{GUT}(t^+) = A_{GUT}(t^-) + Dose \times F_1
$$

Maternal plasma concentration:

$$
C_{MAT} =
\frac{1000 \times A_{MAT}}{V_2}
$$

Fetal (umbilical cord plasma) concentration:

$$
C_{FET} =
\frac{1000 \times A_{FET}}{V_3}
\times PMF
$$

The metformin dose is expressed in mg, and maternal and fetal plasma concentrations are expressed in ng/mL.

## **Population PK Parameters**

The final population PK parameters were reconstructed from Table 2 of Charles et al. (2006).

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| KA | Maternal absorption rate constant | 0.30 | h⁻¹ |
| CL | Maternal systemic clearance | 28 | L/h/70 kg |
| V2 | Maternal volume of distribution | 190 | L/70 kg |
| PMF | Maternal–fetal partition coefficient | 1.07 | — |
| TEQ | Maternal–fetal equilibration half-life | 5 | min |
| F1 | Maternal oral bioavailability | 0.5 | — |
| REF_WT | Reference maternal body weight | 70 | kg |
| POW_CL | Body weight exponent on CL | 0.75 | — |
| POW_V | Body weight exponent on V2 | 1 | — |
| WT_FET | Assumed fetal and amniotic fluid weight equivalent | 4 | kg |

KA, TEQ, and F1 were fixed during model development.

Unlike models estimating apparent clearance (CL/F) and apparent volume of distribution (V/F), this model explicitly incorporates a fixed oral bioavailability.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Maternal body weight (WT) | CL | Allometric |
| Maternal body weight (WT) | V2 | Linear |
| Maternal body weight (WT) | V3 | Derived from V2 and WT |

Individual maternal clearance calculation:

$$
CL_i =
28 \times
\left(\frac{WT_i}{70}\right)^{0.75}
\times e^{\eta_{CL}}
$$

Individual maternal volume of distribution calculation:

$$
V_{2,i} =
190 \times
\left(\frac{WT_i}{70}\right)
\times e^{\eta_{V2}}
$$

Individual maternal–fetal partition coefficient:

$$
PMF_i = 1.07 \times e^{\eta_{PMF}}
$$

Maternal body weight scaling was incorporated a priori. Neither maternal age nor additional body weight effects were identified as significant predictors of PK in the original analysis.

## **Maternal–Fetal Drug Transfer**

The maternal–fetal equilibration rate constant was calculated from the fixed equilibration half-life:

$$
K_{EQ} = \frac{\ln(2)}{T_{EQ}}
$$

The equilibration half-life was converted from minutes to hours:

$$
T_{EQ} = \frac{5}{60} \text{ h}
$$

Therefore:

$$
K_{EQ} =
\frac{\ln(2)}{5/60}
= 8.318 \text{ h}^{-1}
$$

Fetal compartment volume:

$$
V_{3,i} = V_{2,i} \times \frac{4}{WT_i}
$$

Intercompartmental clearance:

$$
Q_i = V_{3,i} \times K_{EQ}
$$

The partition coefficient was applied to the predicted fetal concentration rather than directly to the intercompartmental transfer rates, consistent with Appendix 2 of the original publication.

## **Derived PK Parameters**

| Parameter | Description | Value reported in publication | Unit |
|---|---|---:|---|
| t1/2 | Maternal elimination half-life | 5.1 | h |
| KEQ | Maternal–fetal equilibration rate constant | 0.139 | min⁻¹ (corrected unit) |
| Q | Intercompartmental clearance | 90.7 | L/h |
| V3 | Fetal compartment volume | 10.9 | L |

For a typical 70 kg patient, the reconstructed model gives:

$$
V_3 = 190 \times \frac{4}{70}
= 10.857 \text{ L}
$$

$$
Q = 10.857 \times 8.318
= 90.31 \text{ L/h}
$$

The individual maternal elimination half-life proxy was calculated as:

$$
t_{1/2,i} = \frac{\ln(2)V_{2,i}}{CL_i}
$$

This expression does not represent the exact terminal half-life of the complete two-compartment model.

## **Interindividual Variability (IIV)**

IIV was implemented using exponential random effects.

The reported CV (%) values were converted to variances assuming lognormally distributed individual parameters.

$$
\omega^2 =
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
$$

| Parameter | IIV (CV%) | Variance (ω²) |
|---|---:|---:|
| CL | 17.1 | 0.028822 |
| V2 | 46.3 | 0.194225 |
| PMF | 36.3 | 0.123782 |

No IIV was estimated for KA, TEQ, or F1.

### **Correlation between CL and V2**

The correlation coefficient between ETA_CL and ETA_V2 was reported as 0.55.

$$
\rho_{CL,V2} = 0.55
$$

Covariance calculation:

$$
Cov(\eta_{CL},\eta_{V2})
=
0.55 \times
\sqrt{0.028822}
\times
\sqrt{0.194225}
= 0.041150
$$

Variance-covariance matrix:

$$
\Omega =
\begin{bmatrix}
0.028822 & 0.041150 & 0 \\
0.041150 & 0.194225 & 0 \\
0 & 0 & 0.123782
\end{bmatrix}
$$

## **Residual Unexplained Variability (RUV)**

A common additive residual error model was implemented for maternal and fetal plasma concentrations.

| Parameter | Estimate | Unit |
|---|---:|---|
| Additive error (SD) | 0.32 | mg/L |
| Additive error (SD) | 320 | ng/mL |
| Additive error variance (σ²) | 102400 | (ng/mL)² |

$$
C_{MAT,obs} =
C_{MAT,pred} + \epsilon_{ADD}
$$

$$
C_{FET,obs} =
C_{FET,pred} + \epsilon_{ADD}
$$

$$
\epsilon_{ADD} \sim N(0,102400)
$$

The same residual variance was applied to both maternal and fetal observations, with independent residual errors for individual observations.

## **Model Reconstruction and Simulation**

The Charles maternal–fetal PK model was reconstructed based on the reported PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations of maternal and fetal metformin concentration-time profiles.

The model incorporates maternal body weight, fixed oral bioavailability, maternal–fetal equilibration, placental partitioning, and correlated IIV between maternal clearance and volume of distribution.

## **NONMEM Code**

```NONMEM
$PROBLEM CHARLES METFORMIN MATERNAL-FETAL POPPK MODEL 2006

$INPUT ID TIME AMT DV EVID MDV CMT RATE AGE WT

$DATA metformin_charles_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

FSZCL = (WT/70)**0.75
FSZV  = WT/70

KA  = THETA(1)

CL  = THETA(2)*FSZCL*EXP(ETA(1))

V2  = THETA(3)*FSZV*EXP(ETA(2))

PMF = THETA(4)*EXP(ETA(3))

TEQ = THETA(5)

KEQ = LOG(2)/TEQ

V3 = V2*4/WT

Q = V3*KEQ

F1 = THETA(6)

; Concentrations in ng/mL
S2 = V2/1000

; Fetal concentration includes partition coefficient
S3 = V3/(1000*PMF)

CLKG = CL/WT

V2KG = V2/WT

HLIFE = LOG(2)*V2/CL

$ERROR

CM = 1000*A(2)/V2

CF = 1000*A(3)/V3*PMF

IPRED = CM

IF (CMT.EQ.3) THEN
  IPRED = CF
ENDIF

Y = IPRED + EPS(1)

IRES = DV-IPRED

$THETA

0.30 FIX        ; KA (1/h)
(0,28)          ; Maternal CL (L/h/70 kg)
(0,190)         ; Maternal V2 (L/70 kg)
(0,1.07)        ; Maternal-fetal partition coefficient
0.083333333 FIX ; Equilibration half-life (h)
0.5 FIX         ; Oral bioavailability

$OMEGA BLOCK(2)

0.02882164
0.04115041 0.19422460

$OMEGA

0.12378190      ; ETA_PMF

$SIGMA

102400          ; Additive residual variance (ng/mL)^2

$ESTIMATION METHOD=1 INTERACTION MAXEVAL=9999 PRINT=5 NOABORT

$COVARIANCE

$TABLE ID TIME AMT DV EVID MDV CMT AGE WT
IPRED IRES CM CF KA CL V2 V3 Q PMF TEQ KEQ
CLKG V2KG HLIFE
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_charles_tab.csv
```

### **NONMEM Dataset**

| Variable | Description | Unit |
|---|---|---|
| ID | Patient identifier | — |
| TIME | Time after first dose | h |
| AMT | Administered metformin dose | mg |
| DV | Observed maternal or fetal concentration | ng/mL |
| EVID | Event identifier | — |
| MDV | Missing dependent variable indicator | — |
| CMT | Compartment identifier | — |
| RATE | Administration rate | mg/h |
| AGE | Maternal age | years |
| WT | Maternal body weight | kg |

Compartment identifiers:

| CMT | Compartment |
|---:|---|
| 1 | Maternal oral dosing compartment |
| 2 | Maternal plasma concentration |
| 3 | Fetal (umbilical cord plasma) concentration |

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Charles 2006 metformin
- Maternal-fetal population PK model

$PARAM @annotated
KA      : 0.30     : Maternal absorption rate constant (1/h)
CL      : 28       : Maternal systemic clearance (L/h/70 kg)
V2      : 190      : Maternal volume of distribution (L/70 kg)
PMF     : 1.07     : Maternal-fetal partition coefficient
TEQ     : 0.083333333 : Equilibration half-life (h)
BIO     : 0.5      : Maternal oral bioavailability

WT      : 70       : Maternal body weight (kg)
REF_WT  : 70       : Reference maternal body weight (kg)
WT_FET  : 4        : Assumed fetal weight equivalent (kg)

POW_CL  : 0.75     : Body weight exponent on CL
POW_V   : 1        : Body weight exponent on V2

$CMT @annotated
GUT : Maternal dosing/absorption compartment (mg)
MAT : Maternal central compartment (mg)
FET : Fetal distribution compartment (mg)

$OMEGA @block @labels ETA_CL ETA_V2
0.02882164
0.04115041 0.19422460

$OMEGA @labels ETA_PMF
0.12378190

$SIGMA @labels EPS_ADD
102400

$MAIN

double FSZCL = pow(WT/REF_WT, POW_CL);

double FSZV = pow(WT/REF_WT, POW_V);

double KAi = KA;

double CLi = CL * FSZCL * exp(ETA_CL);

double V2i = V2 * FSZV * exp(ETA_V2);

double PMFi = PMF * exp(ETA_PMF);

double KEQ = log(2.0)/TEQ;

double V3i = V2i * WT_FET/WT;

double Qi = V3i * KEQ;

F_GUT = BIO;

double CLKG = CLi/WT;

double V2KG = V2i/WT;

double HLIFE = log(2.0)*V2i/CLi;

$ODE

dxdt_GUT = -KAi * GUT;

dxdt_MAT = KAi * GUT
           - (CLi/V2i) * MAT
           - (Qi/V2i) * MAT
           + (Qi/V3i) * FET;

dxdt_FET = (Qi/V2i) * MAT
           - (Qi/V3i) * FET;

$TABLE

capture CM_ngmL = 1000.0 * MAT/V2i;

capture CF_ngmL = 1000.0 * FET/V3i * PMFi;

capture IPRED_MAT = CM_ngmL;

capture IPRED_FET = CF_ngmL;

capture DV_MAT = IPRED_MAT + EPS_ADD;

capture DV_FET = IPRED_FET + EPS_ADD;

$CAPTURE
KAi CLi V2i V3i PMFi Qi KEQ TEQ
WT BIO CLKG V2KG HLIFE

'

mod <- mcode("metformin_charles_pk", metformin_pk)
```

## **Simulation**

### **Multiple-Dose Administration**

```r
# Example: Metformin 500 mg BID for 7 days
# Typical patient without IIV or RUV

dose <- ev(
  amt = 500,
  ii = 12,
  addl = 13,
  cmt = 1
)

out <- mod %>%
  param(WT = 70) %>%
  zero_re() %>%
  mrgsim(
    events = dose,
    end = 168,
    delta = 0.1
  ) %>%
  as_tibble()
```

### **Maternal and Fetal Concentration-Time Profiles**

```r
library(tidyr)

out_long <- out %>%
  select(time, CM_ngmL, CF_ngmL) %>%
  pivot_longer(
    cols = c(CM_ngmL, CF_ngmL),
    names_to = "Compartment",
    values_to = "Concentration"
  ) %>%
  mutate(
    Compartment = recode(
      Compartment,
      CM_ngmL = "Maternal",
      CF_ngmL = "Fetal"
    )
  )

ggplot(
  out_long,
  aes(time, Concentration, color = Compartment)
) +
  geom_line(linewidth = 0.8) +
  labs(
    title = "Metformin - Charles et al. (2006)",
    subtitle = "500 mg BID",
    x = "Time (h)",
    y = "Plasma metformin concentration (ng/mL)"
  ) +
  theme_classic()
```

## **Note**

The model was developed to characterize the pharmacokinetics of metformin during late pregnancy and to estimate maternal and fetal drug exposure.

The model incorporates a maternal-fetal partition coefficient of 1.07, indicating substantial placental transfer of metformin, with predicted fetal plasma concentrations approaching maternal plasma concentrations at equilibrium.

An inconsistency was identified between Table 2 and Appendix 2 of the original publication. KA was reported as 0.30 h⁻¹ in Table 2 but was fixed at 0.4 h⁻¹ in the Appendix 2 NONMEM control stream. The current reconstruction adopts the final parameter estimate of 0.30 h⁻¹ reported in Table 2.

An apparent unit error was also identified for KEQ in Table 2. The fixed equilibration half-life of five minutes corresponds to an equilibration rate constant of 0.139 min⁻¹ or approximately 8.318 h⁻¹, rather than 0.139 h⁻¹. The latter would be inconsistent with the reported intercompartmental clearance.

The final population parameter estimates reported in Table 2 were used instead of the initial parameter estimates presented in Appendix 2.

## **Model Limitations**

- The model was developed in women during late pregnancy and may not be applicable to earlier stages of pregnancy or the postpartum period.
- Maternal PK sampling was sparse, limiting the characterization of absorption and distribution kinetics.
- KA, maternal oral bioavailability, and maternal-fetal equilibration half-life were fixed during model development.
- The fetal compartment volume was derived from maternal body weight and maternal volume of distribution rather than directly estimated from fetal measurements.
- Fetal exposure was characterized primarily using umbilical cord plasma concentrations obtained at delivery.
- Gestational age-dependent physiological changes and placental transporter activity were not explicitly modeled.
- Renal function was not explicitly incorporated as a covariate on maternal clearance.
- The model does not characterize pharmacodynamic responses or fetal safety outcomes.
- Further validation is required before application to individualized maternal dosing or prediction of fetal exposure throughout pregnancy.



Updated 12/01/2026, by Merilyn.
