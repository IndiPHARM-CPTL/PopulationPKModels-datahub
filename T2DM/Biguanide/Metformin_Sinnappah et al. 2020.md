# **Metformin – Sinnappah et al. (2020)**

**Drug class:** Biguanide - Metformin

**Model type:** PopPK model for patients with intermittent haemodialysis clearance

**Patient population:** Patients with T2DM and end-stage kidney disease (n = 5)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Sinnappah KA, Kuan IHS, Thynne TRJ, Doogue MP, Wright DFB. The pharmacokinetics of metformin in patients receiving intermittent haemodialysis. Br J Clin Pharmacol. 2020;86(7):1430–1443.
DOI: [10.1111/bcp.14244](https://doi.org/10.1111/bcp.14244)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026). *PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software]. [GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Baseline Characteristics | Median (range) |
|---|---|
| Age (years) | 68 (61–82) |
| Body weight (kg) | 80 (78–102) |
| Height (m) | 1.68 (1.57–1.80) |
| BMI (kg/m²) | 31.5 (27.0–33.8) |
| Duration of haemodialysis (months) | 18 (8–22) |

| Study Characteristics | Value |
|---|---|
| Patient population | T2DM with end-stage kidney disease |
| Sample size | 5 |
| Male | 3 (60%) |
| Female | 2 (40%) |
| Anuric patients | 5 (100%) |
| Total PK observations | 184 |
| PK observations included in final model | 180 |
| Study duration | 4 weeks |
| Haemodialysis frequency | Three times weekly |
| Haemodialysis duration | Approximately 4 h per session |
| Study metformin regimen | 500 mg immediately after haemodialysis |
| Bioanalytical method | UPLC-MS |
| LLOQ | 0.02 mg/L (20 ng/mL) |

### **Individual Patient Characteristics**

| Characteristic | Patient 1 | Patient 2 | Patient 3 | Patient 4 | Patient 5 |
|---|---|---|---|---|---|
| Sex | Female | Male | Male | Female | Male |
| Age (years) | 64 | 61 | 75 | 68 | 82 |
| Weight (kg) | 80 | 102 | 78 | 92 | 78 |
| BMI (kg/m²) | 32.5 | 31.5 | 27.0 | 33.8 | 27.6 |
| Anuria | Yes | Yes | Yes | Yes | Yes |
| Cause of renal failure | Reflux nephropathy | T2DM | Renal artery stenosis | T2DM | T2DM |

## **Structural Model**
- Two-compartment model with first-order absorption and elimination.

## **Model Structure**

```mermaid
flowchart TD
    GUT[Absorption compartment] -->|Ka| CENT[Central compartment]
    CENT -->|Q/V2| PERI[Peripheral compartment]
    PERI -->|Q/V3| CENT

    CENT -->|CLNR/V2| NR[Nonrenal elimination]
    CENT -->|CLR/V2| RENAL[Renal elimination]
    CENT -->|CLHD/V2| DIAL[Haemodialysis elimination]

    HD[Dialysis status] -.-> DIAL
    ID1[Patient-specific effect] -.-> NR
```

Renal elimination was fixed to zero in the final model.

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
\frac{CL_{TOTAL}}{V_2}A_{CENT}
-
\frac{Q}{V_2}A_{CENT}
+
\frac{Q}{V_3}A_{PERI}
```

```math
\frac{dA_{PERI}}{dt}
=
\frac{Q}{V_2}A_{CENT}
-
\frac{Q}{V_3}A_{PERI}
```

```math
C_p=
\frac{1000 \times A_{CENT}}{V_2}
```

## **Population PK Parameters**

| Parameter | Description | Duong et al. (2017) | Sinnappah et al. (2020) | Unit | RSE (%) |
|---|---|---:|---:|---|---:|
| CLNR/F | Apparent nonrenal clearance | 1.6 | 0.49 | L/h | 37.4 |
| CLR/F | Renal clearance parameter | 17 | 0 | L/h | Fixed |
| CLHD | Haemodialysis clearance | — | 11.4 | L/h | 16.4 |
| Q/F | Intercompartmental clearance | 13 | 5.2 | L/h | 27.0 |
| V2/F | Central volume of distribution | 123 | 17.5 | L | 16.5 |
| V3/F | Peripheral volume of distribution | 335 | 48.6 | L | 27.9 |
| KA | Absorption rate constant | 0.51 | 0.07 | h⁻¹ | 15.4 |
| THETA_ID1 | Subject-specific clearance multiplier | — | 3.2 | — | 59.7 |
| F1 | Oral bioavailability parameter | 0.55 | 0.55 | — | Fixed |

### **Parameter Estimates from Appendix Table A4**

| Parameter | Table 1 | Appendix Table A4 |
|---|---:|---:|
| CLNR | 0.49 | 0.486 |
| CLHD | 11.4 | 11.396 |
| Q | 5.2 | 5.250 |
| V2 | 17.5 | 17.492 |
| V3 | 48.6 | 48.627 |
| KA | 0.07 | 0.077 |
| THETA_ID1 | 3.2 | 3.183 |
| Proportional residual error | 0.25 | 0.248 |

## **Clearance Model**

```math
CL_{TOTAL}(t)
=
CL_{NR}
+
CL_R
+
CL_{HD}(t)
```

Between haemodialysis sessions:

```math
CL_{NONHD}
=
CL_{NR}+CL_R
```

```math
CL_R=0
```

Therefore:

```math
CL_{NONHD}
=
CL_{NR}
```

For a typical subject:

```math
CL_{NONHD}
=
0.49 \ \mathrm{L/h}
```

### **Haemodialysis Clearance**

| Dialysis status | HD |
|---|---:|
| Outside haemodialysis | 0 |
| During haemodialysis | 1 |

```math
CL_{HD}(t)
=
11.4 \times HD(t)
```

Total clearance:

```math
CL_{TOTAL}(t)
=
CL_{NR}+11.4 \times HD(t)
```

For a typical subject:

| Condition | Typical Model Clearance (L/h) |
|---|---:|
| Outside haemodialysis | 0.49 |
| During haemodialysis | 11.89 |

These values follow the numerical parameterization adopted in the reconstruction.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Haemodialysis status | CLHD | Time-varying binary indicator |
| Anuria | CLR | Fixed to zero |
| Patient 1 indicator | CLNR | Multiplicative fractional effect |

No general demographic covariate model was developed for nondialytic pharmacokinetics.

### **Individual Nonrenal Clearance**

```math
CL_{NR,i}
=
0.49
\times
3.2^{ID1_i}
\times
e^{\eta_{CL}}
```

Where:

- ID1 = 0: Typical subject.
- ID1 = 1: Original study subject 1.

For the original study subject 1, before incorporating IIV:

```math
CL_{NR,ID1}
=
0.49 \times 3.2
=
1.568 \ \mathrm{L/h}
```

The subject-specific multiplier is not a general population covariate and should not be applied to new virtual individuals.

### **Individual Central Volume of Distribution**

```math
V_{2,i}
=
17.5 \times e^{\eta_{V2}}
```

### **Individual Bioavailability Parameter**

```math
F_{1,i}
=
0.55 \times e^{\eta_{F1}}
```

The typical bioavailability was fixed to 0.55 because absolute bioavailability was not identifiable from oral concentration data alone.

The published lognormal distribution was retained for reconstruction. This distribution may generate values greater than 1, and therefore should not automatically be interpreted as a physiologically bounded absolute bioavailability distribution.

## **IIV**

Between-subject variability was fixed to estimates from Duong et al. (2017) to improve parameter stability.

```math
P_i=
P_{TV} \times e^{\eta_i}
```

| Parameter | Reported CV (%) | Variance (ω²) | Estimation Status |
|---|---:|---:|---|
| CLNR | 69 | 0.476 | Fixed |
| V2 | 36 | 0.130 | Fixed |
| F1 | 29 | 0.084 | Fixed |

Appendix Table A4 provides the original variance estimates directly.

The CV values in Table 1 correspond approximately to:

```math
CV(\%)=
100\sqrt{\omega^2}
```

For example:

```math
100\sqrt{0.476}
=
68.99\%
```

Therefore, the published variance estimates were used directly instead of converting the reported CV percentages using an alternative equation.

### **Variance-Covariance Matrix**

No off-diagonal covariance terms were retained in the final model.

Random effect order: ETA_CL, ETA_V2, ETA_F1.

```math
\Omega=
\begin{bmatrix}
0.476 & 0 & 0 \\
0 & 0.130 & 0 \\
0 & 0 & 0.084
\end{bmatrix}
```

No IIV was retained for KA, Q, V3, or CLHD.

## **IOV**

No interoccasion variability was reported in the final model.

## **RUV**

A combined additive and proportional residual error model was implemented.

```math
C_{obs}
=
C_{pred}(1+\epsilon_{PROP})
+
\epsilon_{ADD}
```

| Parameter | Reported Estimate | Variance (σ²) | RSE (%) |
|---|---:|---:|---:|
| Proportional residual error SD | 0.25 | 0.0625 | 7.3 |
| Additive residual error SD (mg/L) | 0.01 | 0.0001 | Fixed |
| Additive residual error SD (ng/mL) | 10 | 100 | Fixed |

### **Proportional Residual Error**

```math
\sigma^2_{PROP}
=
0.25^2
=
0.0625
```

### **Additive Residual Error**

Conversion from mg/L to ng/mL:

```math
SD_{ADD}
=
0.01 \times 1000
=
10 \ \mathrm{ng/mL}
```

```math
\sigma^2_{ADD}
=
10^2
=
100
```

The reported residual error coefficients were interpreted as standard deviations, consistent with the combined residual error model described by Duong et al. (2017).

## **Bioavailability Parameterization**

The original publication labels CLNR, V2, V3, and Q as apparent PK parameters while also reporting a fixed bioavailability parameter of 0.55.

The reconstructed model provisionally applies the reported numerical compartment parameters together with the explicitly reported bioavailability parameter.

The original NONMEM control stream would be required to confirm the precise scaling convention and whether the published apparent parameters were adjusted internally for absolute bioavailability.

The numerical parameters should not be interpreted as independently identifiable absolute clearance or distribution volumes.

## **Model Reconstruction and Simulation**

The Sinnappah PopPK model was reconstructed in NONMEM and R with the mrgsolve package to describe metformin concentration-time profiles during and between intermittent haemodialysis sessions.

The haemodialysis clearance component is activated and deactivated using a time-varying HD indicator.

Because of uncertainty in the published parameterization, the reconstructed model remains provisional.

## **NONMEM Code**

```nonmem
$PROBLEM SINNAPPAH METFORMIN HAEMODIALYSIS POPPK MODEL 2020

$INPUT ID TIME AMT DV EVID MDV CMT RATE HD ID1

$DATA metformin_sinnappah_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

TVCLNR = THETA(1)
TVCLR  = THETA(2)
TVCLHD = THETA(3)

TVQ    = THETA(4)
TVV2   = THETA(5)
TVV3   = THETA(6)

TVKA   = THETA(7)
THID1  = THETA(8)
TVF1   = THETA(9)

; Individual nonrenal clearance

CLNR = TVCLNR*EXP(ETA(1))

IF (ID1.EQ.1) THEN
    CLNR = CLNR*THID1
ENDIF

; Renal clearance fixed to zero

CLR = TVCLR

; Haemodialysis clearance

CLHD = 0

IF (HD.EQ.1) THEN
    CLHD = TVCLHD
ENDIF

; Total clearance

CL = CLNR+CLR+CLHD

; Distribution parameters

V2 = TVV2*EXP(ETA(2))
V3 = TVV3
Q  = TVQ

; Absorption and bioavailability

KA = TVKA
F1 = TVF1*EXP(ETA(3))

; Concentrations in ng/mL

S2 = V2/1000

$ERROR

IPRED = F

Y = IPRED*(1+EPS(2))+EPS(1)

IRES = DV-IPRED

$THETA

(0,0.49)      ; Nonrenal clearance (L/h)
0 FIX         ; Renal clearance
(0,11.4)      ; Haemodialysis clearance (L/h)
(0,5.2)       ; Q (L/h)
(0,17.5)      ; V2 (L)
(0,48.6)      ; V3 (L)
(0,0.07)      ; KA (1/h)
(0,3.2)       ; Subject 1 clearance multiplier
0.55 FIX      ; Typical bioavailability

$OMEGA

0.476 FIX     ; ETA_CL
0.130 FIX     ; ETA_V2
0.084 FIX     ; ETA_F1

$SIGMA

100 FIX       ; Additive variance (ng/mL)^2
0.0625        ; Proportional variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED HD ID1 CLNR CLR CLHD CL V2 V3 Q KA F1
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_sinnappah_tab.csv
```

### **Time-Varying Haemodialysis Status in NONMEM**

For standard PREDPP interval handling, the HD flag must describe the clearance state over the interval leading to the current event record.

For example, a dialysis session starting at hour 44 and ending at hour 48:

| TIME | HD | Interpretation |
|---:|---:|---|
| 0 | 0 | Initial nondialytic period |
| 44 | 0 | Nondialytic interval ends |
| 45 | 1 | Intradialytic interval |
| 46 | 1 | Intradialytic interval |
| 47 | 1 | Intradialytic interval |
| 48 | 1 | Final intradialytic interval |
| 49 | 0 | Nondialytic interval resumes |

Records must be inserted at every dialysis start and stop time to prevent incorrect application of haemodialysis clearance over adjacent intervals.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Sinnappah et al. 2020 metformin
- Two-compartment model
- Intermittent haemodialysis clearance
- Provisional bioavailability parameterization

$PARAM @annotated

CLNR     : 0.49  : Nonrenal clearance (L/h)
CLR      : 0     : Renal clearance (L/h)
CLHD     : 11.4  : Haemodialysis clearance (L/h)

Q        : 5.2   : Intercompartmental clearance (L/h)
V2       : 17.5  : Central volume of distribution (L)
V3       : 48.6  : Peripheral volume of distribution (L)

KA       : 0.07  : Absorption rate constant (1/h)

THETA_F1 : 0.55  : Typical oral bioavailability
THETA_ID1: 3.2   : Subject-specific clearance multiplier

HD       : 0     : Haemodialysis status (0 or 1)
ID1      : 0     : Original subject 1 indicator (0 or 1)

$CMT @annotated

GUT  : Absorption compartment (mg)
CENT : Central compartment (mg)
PERI : Peripheral compartment (mg)

$OMEGA @labels ETA_CL ETA_V2 ETA_F1

0.476
0.130
0.084

$SIGMA @labels EPS_ADD EPS_PROP

100
0.0625

$MAIN

double KAi = KA;

// Individual nonrenal clearance

double CLNRi = CLNR * exp(ETA_CL);

if(ID1 == 1) {
  CLNRi = CLNRi * THETA_ID1;
}

// Renal clearance

double CLRi = CLR;

// Time-varying haemodialysis clearance

double CLHDi = 0.0;

if(HD == 1) {
  CLHDi = CLHD;
}

// Total clearance

double CLi = CLNRi + CLRi + CLHDi;

// Distribution parameters

double V2i = V2 * exp(ETA_V2);
double V3i = V3;
double Qi  = Q;

// Individual bioavailability

double F1i = THETA_F1 * exp(ETA_F1);

F_GUT = F1i;

$ODE

dxdt_GUT = -KAi * GUT;

dxdt_CENT = KAi * GUT
            - (CLi/V2i) * CENT
            - (Qi/V2i) * CENT
            + (Qi/V3i) * PERI;

dxdt_PERI = (Qi/V2i) * CENT
            - (Qi/V3i) * PERI;

$TABLE

capture CP_ngmL = 1000.0 * CENT/V2i;

capture IPRED = CP_ngmL;

capture DV = IPRED * (1.0 + EPS_PROP) + EPS_ADD;

$CAPTURE

KAi CLNRi CLRi CLHDi CLi
V2i V3i Qi F1i
HD ID1

'

mod <- mcode("metformin_sinnappah_pk", metformin_pk)
```

## **Example Simulation: Intermittent Haemodialysis**

The following research simulation uses the conditions described in Appendix Figure A6:

- One metformin dose at time zero.
- Haemodialysis beginning at hour 44.
- Haemodialysis lasting 4 hours.
- A typical individual without random effects.

```r
sim_data <- data.frame(
  ID = 1,
  time = seq(0, 60, by = 0.1),
  amt = 0,
  cmt = 2,
  evid = 0,
  HD = 0,
  ID1 = 0
)

# Dialysis status at each time point

sim_data$HD[
  sim_data$time >= 44 &
  sim_data$time < 48
] <- 1

# Insert intervention records at dialysis start and stop

sim_data$evid[
  sim_data$time %in% c(44, 48)
] <- 2

# Initial oral dose

sim_data$amt[sim_data$time == 0] <- 500
sim_data$cmt[sim_data$time == 0] <- 1
sim_data$evid[sim_data$time == 0] <- 1

# Typical individual simulation

out <- mod %>%
  zero_re() %>%
  data_set(sim_data) %>%
  mrgsim(nocb = FALSE) %>%
  as_tibble()

# Concentration-time profile

ggplot(out, aes(time, CP_ngmL)) +
  annotate(
    "rect",
    xmin = 44,
    xmax = 48,
    ymin = -Inf,
    ymax = Inf,
    alpha = 0.2,
    fill = "lightblue"
  ) +
  geom_line(linewidth = 1) +
  labs(
    title = "Sinnappah et al. (2020): Metformin PK",
    subtitle = "Shaded area represents haemodialysis",
    x = "Time (h)",
    y = "Metformin concentration (ng/mL)"
  ) +
  theme_bw()
```

The `nocb = FALSE` setting implements last-observation-carried-forward handling of the dialysis status. It prevents dialysis clearance from being activated prematurely over the interval preceding the start of dialysis.

This example is intended for structural model verification, not clinical dosing recommendations.

## **Model Validation**

The original model was evaluated using:

- Individual concentration-time fits.
- Goodness-of-fit plots.
- Conditional weighted residuals.
- Objective function values.
- Precision of parameter estimates.

A conventional visual predictive check was not performed because dialysis start and stop times differed between individuals.

No external validation dataset was available.

## **Note**

- The model was developed from only five patients with T2DM undergoing intermittent haemodialysis, limiting population generalizability.
- All subjects were anuric. The model should not be extrapolated directly to patients with residual renal function.
- Between-subject variability was fixed to estimates from a previously published nondialytic population rather than estimated in the haemodialysis population.
- The patient-specific clearance multiplier was estimated for one individual and is not generalizable.
- Interdialytic pharmacokinetics were poorly characterized because of sparse sampling between dialysis sessions.
- The estimated nonrenal clearance may reflect uncharacterized distribution or other unexplained processes rather than true metabolic clearance.
- Haemodialysis clearance was modeled as a constant value during dialysis. The final model did not retain between-subject variability or effects of dialyser type on haemodialysis clearance.
- The apparent PK parameter notation and explicit bioavailability parameter require clarification from the original control stream.
- The absorption rate constant differed between Table 1 (0.07 h⁻¹) and Appendix Table A4 (0.077 h⁻¹).
- Preliminary reconstruction using the reported parameters produced a later peak concentration than the approximately 4-hour peak described for Appendix Figure A6. The reported parameters were retained without empirical adjustment.
- External validation of the reconstructed model has not been performed.
- This model is intended for pharmacokinetic research only. Metformin remains contraindicated in patients with eGFR below 30 mL/min/1.73 m² under US prescribing information.

Updated 12/11/2026, by Merilyn.

